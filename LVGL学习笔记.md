
- #### **LVGL9.1.0暂无RGB332格式，使用RGB565格式然后转换为8色** 
    ```
    // 获取当前地址的颜色，从rgb565拆成rgb分量
    color_cur = color_p[1] << 8 | color_p[0];
    r_cur = (color_cur >> 11) & 0x1F;
    g_cur = (color_cur >> 5) & 0x3F;
    b_cur = color_cur & 0x1F;
    
    //量化颜色，转成2位
    if(r_cur > 31 / 2) bitWrite(jdi_color, 3, 1);  // 31
    if(g_cur > 63 / 2) bitWrite(jdi_color, 2, 1);  // 63
    if(b_cur > 31 / 2) bitWrite(jdi_color, 1, 1);  // 31
    ```
---    
- #### **屏幕调整为整行刷新**
    ```
    /****** 添加显示屏的全局回调,用来强制小部件整行刷新，而不是局部刷新
    lv_display_add_event_cb(disp, globalCallback, LV_EVENT_INVALIDATE_AREA, NULL);
    void globalCallback(lv_event_t *area)
    {
      // 获取发送事件时传递的参数
      lv_area_t *e = (lv_area_t *)lv_event_get_param(area);
      e->x1 = 0;
      e->x2 = TFT_HOR_RES - 1;
    }
    ```
--- 

- #### **取消使用LVGL自带的内存管理**
    直接使用ESP32C3的内存堆栈，多达230K，美滋滋，
    不然动不动就提示内存溢出
在lv_conf.h文件内修改成以下值

```
#define LV_USE_STDLIB_MALLOC    LV_STDLIB_CLIB
#define LV_USE_STDLIB_STRING    LV_STDLIB_CLIB
#define LV_USE_STDLIB_SPRINTF   LV_STDLIB_CLIB
```

--- 

- #### **如何在LVGL使用实体按键**
1. 初始化（伪）输入设备驱动程序

```
indev = lv_indev_create();                      // 使用当前的屏幕能全局
lv_indev_set_type(indev, LV_INDEV_TYPE_KEYPAD); // 类型设置为键盘、按键
lv_indev_set_read_cb(indev, my_keypad_read);    // 设置回调函数
// 读取按键
void my_keypad_read(lv_indev_t *indev, lv_indev_data_t *data)
{
  static uint32_t last_key = 0;
  int8_t act_key = getKey(); //获取哪个按键被按下
  if (act_key != 0)
  {
    data->state = LV_INDEV_STATE_PRESSED;
    if      (act_key == 1) act_key = LV_KEY_ENTER;  // 按下
    else if (act_key == 2) act_key = LV_KEY_PREV;   // 左
    else if (act_key == 3) act_key = LV_KEY_NEXT;  // 右
    last_key = act_key;
  }
  else
  {
    data->state = LV_INDEV_STATE_RELEASED;
  }
  data->key = last_key;
}
```
2. 创建组，将按键绑定到组
```
  group_my = lv_group_create();        // 创建组
  lv_indev_set_group(indev, group_my); // 将组邦定到按键
```

3. 将对象邦定到组，就可以通过按键切换焦点，LV_KEY_PREV和LV_KEY_NEXT
```
  lv_group_add_obj(group_my, sw);    // 将对象邦定到组
  lv_group_add_obj(group_my, page1); // 将对象邦定到组
```

--- 

-  #### **在初始化页面的函数内手动设置初始焦点对象时（lv_group_focus_obj()），组件较多时会崩，原因未知** 
    - 临时解决方法：在事件回调函数里面切换就不会崩
    ```
    if (firstEvent) // 首次进入该事件时
    {
      Serial.println("切换至第一个焦点");
      firstEvent = 0;
      lv_obj_t *child = lv_obj_get_child(page2, 0);
      // LV_LOG_USER("child:%p", child);
      lv_group_focus_obj(child);
    }
    ```
---
-  #### **移除事件回调的操作** 
    ```
    uint32_t event_cnt = lv_obj_get_event_count(obj);
    for (uint32_t i = 0; i < event_cnt; i++)
    {
      lv_event_dsc_t *event_dsc = lv_obj_get_event_dsc(obj, 0);
      if (lv_event_dsc_get_cb(event_dsc) == event_code) // event_code表示你的回调函数的名称
      {
        bool ok = lv_obj_remove_event(obj, 0);
      }
    }
    ```
-  #### **提示 缓冲区 buf1未对齐 解决方法**
lv_conf.h里修改
```
#define LV_DRAW_BUF_ALIGN 1
```


-  #### **多线程操作要加互斥锁**

```
    // 某个任务内切换界面互斥锁
    xSemaphoreTake(lvgl_mutex, portMAX_DELAY); // xSemaphoreGive(lvgl_mutex);
    focusPosOld_save(); // 保存上一个界面的焦点
    display_checkUpdate_init(version, content);
    lv_screen_load_anim(page.p[page.index], LV_SCR_LOAD_ANIM_FADE_IN, GRADUAL_ANIM_TIME, 10, true);
    onGlobalJitter(); // 打开全局抖动
    xSemaphoreGive(lvgl_mutex);

    // 主循环任务互斥锁
    void loop()
    {
      xSemaphoreTake(lvgl_mutex,portMAX_DELAY);
      lv_task_handler();        // 让 GUI 去做它该做的事
      dormantTimeoutDecision(); // 休眠超时决策低电量检测
      my_msgbox_loop();         // 弹窗检测
      xSemaphoreGive(lvgl_mutex);
      vTaskDelay(1);
    ｝
```
-  #### **标签对象的背景颜色和文本内容对齐方式**

```
    lv_obj_t *label= lv_label_create(page.p[page.index]);
    lv_obj_set_size(label, 72, 20);
    lv_label_set_text(label, String(F("你好")).c_str());
    lv_obj_set_style_text_align(label, LV_TEXT_ALIGN_CENTER, 0);// 文本对齐方式
    lv_obj_set_style_bg_opa(label, LV_OPA_100, 0);              // 设置背景颜色透明度
    lv_obj_set_style_bg_color(label, MY_COLOR_YELLOW, 0);       // 设置背景颜色
    lv_obj_set_style_text_color(label, MY_COLOR_BLACK, 0); 
```


