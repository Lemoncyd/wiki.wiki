## 背景介绍

亚马逊BSS(Bluetooth simple setup)是其FSS在蓝牙mesh端的实现方式，目的是实现无感无交互配网，让客户获得快速、简单的愉快体验：

* Mesh配网是的鉴权方式使用Static OOB的方式
* Mesh未配网设备通过Unprovision Beacon中的UUID进行标识
* 配网时authValue使用OOB

本文假设你已经了解了具体的相关流程，亚马逊BSS具体实现原理请参考一下文档：

* [BSS (Bluetooth Mesh) Simple Setup Overview | Frustration-Free Setup](https://developer.amazon.com/zh/docs/frustration-free-setup/bluetooth-mesh-overview.html)
* 集贤微信乐享《[亚马逊BSS测试设备创建流程](https://lexiangla.com/teams/k100010/docs/0aea27c241a411ee8cc28e3a2f934648?company_from=a45f032436ce11ecb2eb8e96c5410237)》

## 设置UUID

* 本6252 mesh SDK中修改了程序通过，写入四元组的方式写入PID, UUID, OOB, MAC。

> **注意**：UUID要和OOB一一对应才可以BSS配网成功
>
> **注意**：PID并没有用在Unprovision Beacon中，主要是填充在广播制造商数据（0xff）中用于Ulamp识别。

```c
static API_RESULT __jx_cli_set_triple(UINT32 argc, UCHAR* argv[])
{
    uint32_t pid;
    uint8_t mac[JX_TRIPLE_MAC_SIZE];
    uint8_t key[16];
    uint8_t uuid[16];
    uint8_t ret;

    if (argc < 4)
    {
        LOG("para err\n", argc);
        return API_FAILURE;
    }

    tri_tuple_key_decrypt((uint8_t *)argv[1]);
    tri_tuple_mac_decrypt((uint8_t *)argv[2]);

    //PID
    sscanf((const char *)argv[0], "%u", &pid);
    if (pid == 0)
    {
        LOG("pid err\n");
        return API_FAILURE;
    }

    //UUID
    if (strlen((const char *)argv[1]) != 32)
    {
        LOG("uuid len err %s\n", argv[1]);
        return API_FAILURE;
    }
    ret = stringtohex((char *)argv[1], uuid, 16);
    if (ret == 0)
    {
        LOG("uuid format err\n");
        return API_FAILURE;
    }

    //OOB
    if (strlen((const char *)argv[2]) != 32)
    {
        LOG("oob len err %s\n", argv[2]);
        return API_FAILURE;
    }
    ret = stringtohex((char *)argv[2], key, 16);
    if (ret == 0)
    {
        LOG("oob format err\n");
        return API_FAILURE;
    }

    //mac
    if (strlen((const char *)argv[3]) != 12)
    {
        LOG("mac len err\n");
        return API_FAILURE;
    }
    ret = stringtohex((char *)argv[3], mac, JX_TRIPLE_MAC_SIZE);
    if (ret == 0)
    {
        LOG("mac format err\n");
        return API_FAILURE;
    }

    //同步到ble mac参数地址中
    uint8_t flash_mac[JX_TRIPLE_MAC_SIZE];
    flash_mac[0] = mac[2];
    flash_mac[1] = mac[3];
    flash_mac[2] = mac[4];
    flash_mac[3] = mac[5];
    flash_mac[4] = mac[0];
    flash_mac[5] = mac[1];

    uint32 address = 0x4000;
    hal_flash_write(address, flash_mac, 6);

    tri_key_aes_encrypt(key);

    ret = jx_triple_write(&pid, mac, uuid, key);

    return ret;
}
```

* 在appl_mesh_sample函数中，把UUID设置到SDK广播参数里：

```c
void appl_mesh_sample (void)
{
    /* 省略了一些代码 */
    /* ....... */
    UI_set_brr_scan_rsp_data();
    APP_config_server_CB_init(UI_app_config_server_callback);

    //复制UUID到UI_lprov_device
    jx_triple_t *triple = jx_triple_get();
    EM_mem_copy(&UI_lprov_device.uuid[0], triple->uuid, MS_DEVICE_UUID_SIZE);
    
    /* 省略了一些代码 */
    /* ....... */
}
```

* 串口写入四元组命令：

```bash
set_tt 3513365703 99852e9a5861525259db058fb59c3ec3 31c6bbbd736ab694b277796ea5cd1883 12093845aa04
```

## 设置OOB

在函数 UI_setup_prov 中通过内部接口 prov_set_static_oob_auth_pl 设置OOB

```c
static void UI_setup_prov(UCHAR role, UCHAR brr)
{
    API_RESULT retval;

    if (PROV_BRR_GATT & brr)
    {
        blebrr_gatt_mode_set(BLEBRR_GATT_PROV_MODE);
        // blebrr_set_gattmode_pl (BLEBRR_GATT_PROV_MODE);
    }

    if (PROV_ROLE_PROVISIONER != role)
    {
        CONSOLE_OUT("Setting up Device for Provisioning ...\n");

        jx_triple_t *triple = jx_triple_get();
        prov_set_static_oob_auth_pl(triple->key, 16);

        /* 省略了一些代码 */
        /* ....... */
    }
}
```

## 结束语

* SDK中实现BSS实现比较简单，但是要保证UUID和OOB写入时与在亚马逊开发后台提交的一致，并一一对应。
* 代码修改完后可以通过nrf mesh app进行验证，配网时选择static oob，并填入写入固件时16进制oob数据进行配网。
