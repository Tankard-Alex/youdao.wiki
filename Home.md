## TestManager执行Rack测试debug记录

#### 刚启动测试就Terminated

- 看TestManager日志，如果出现 Access is denied，则为访问权限问题

  **解决办法**：

  1. 检查TestController 的username，例如原用户名：wcsdomain\\$cale13579！，换成$cale13579！
  2. 检查TestController C盘的property中的shareing权限，是否为full control

#### 测试最终状态为Terminated

##### 前端显示Show Message

- ```powershell
  TerminatingError(): "Exception setting "WindowSize": "Window cannot be wider than 102.
  Parameter name: value.Width
  ```

  登到TestController中，查看已打开的CSIToolkit Powershell窗口的layout属性，可以观察到 width属性值超过了102

  **解决办法**：手动调整将窗口宽度至102以下或关闭

##### 前端不显示Show Message

- 日志报： 'index out of list'

  - 定位此时程序位置，如果未出现copying toolkit successful ，则问题位于程序替换DefaultControllerSettings.ps1和DefaultToolkitSettings.ps1两个文件内容过程中。

    **解决办法**：检查testmanager中的配置的CSIToolkit目录下的两个DefaultSetting文件的编码格式（查看格式用notepad++），如编码为UTF-16-le，则需更改编码格式（改编码用记事本）

  - 观察日志中已经出现 Powershell Running ，且日志中session id的值为空，则问题位于程序未能通过TC的用户名和密码获取到session id

    **解决办法**：更改TestController用户名，尝试去掉  `wcsdomain\`   (加了wcsdomain的用户名即便可以登录甚至可以被TestManager copy Toolkit，但用该用户名获取session id时也是可能获取不到的)

- 日志打印到 Powershell Running 和 pid_num，然后该celery task就succeed了，进一步观察日志中获取到了session id，说明TestManager远程调用TestController的CSITookit执行命令的时候出现了问题。

  **排查思路**：

  1. 从日志中拿到在TestManager中，远程调用时用 os.system()执行的命令，截取到在CSIToolkit中运行的命令，登录TC，尝试在TC本机调CSIToolkit是否能正常生成TestPass-\*\*\*\*\* 文件夹
  2. 查看在TestController文件夹下的StartController.ps1中是否写入了Test-Command相关代码段

#### 前端显示：长时间显示'copying tookit'

是因为Copy失败导致os.system持续阻塞

解决办法：检查TestController C盘的property中的shareing权限，是否为full control

修改
修改23
