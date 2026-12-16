
win10怎么将命令提示符或PowerShell命令输出保存到txt文本文件?
command > D:\output.txt | type D:\output.txt


在使用 Windows 10 操作系统时，将 PowerShell 或「命令提示符」的输出内容保存到文本文件，在许多情况下都能够派上大用场。例如，当您在用命令进行 Troubleshooting 时，将命令输出保存到 TXT 中进行分析会比较方便，也便于提交给其它 IT Pro 请求帮助。

虽然在新版 Windows 10 中，用户已经可以非常方便在 CMD 或 PowerShell 窗口中对选定内容进行复制、粘贴，但步骤也多了不是？下面就为大家介绍，如何将「命令提示符」或 PowerShell 命令结果直接重定向输出到 TXT 文本文件。



将「命令提示符」命令输出保存到文本文件
要将「命令提示符」输出结果保存到文本文件，请使用以下步骤：

1、在「开始」菜单中搜索 cmd——右击「命令提示符」——选择「以管理员身份运行」

2、执行以下命令以将输出保存到文本文件：

command > D:\output.txt
上述示例中 command 代表您所执行的命令， > 表示输出符号， D:\output.txt 表示要输出到的文本文件路径。

3、使用步骤 2 的方法时，命令输出将不再打印到 CMD 窗口中，如果想同时在屏幕中打印出来，可以使用以下命令：

command > D:\output.txt | type D:\output.txt


将PowerShell命令输出保存到文本文件
要将 PowerShell 命令执行结果保存到文本文件，请使用以下步骤：

1、使用 Windows + X 快捷键打开快捷菜单——选择 Windows PowerShell（管理员）

2、执行以下命令以将输出保存到文本文件：

command | Out-File -FilePath D:\output.txt


上述示例中 command 代表您所执行的命令， D:\output.txt 表示要输出到的文本文件路径。

3、我们可以通过以下命令在屏幕上打印出上述命令保存到文本文件中的内容：

Get-Content -Path D:\output.txt
