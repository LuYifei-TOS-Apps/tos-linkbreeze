# LinkBreeze for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open LinkBreeze from the TOS desktop or visit `http://<NAS IP>:19501` on a trusted network. Follow the setup wizard to create the administrator and choose your page's address. Add a link from the dashboard and open the published page to check it.

The `linkbreeze` folder under `/Volume<N>/DockerAppData/linkbreeze/` holds the database, uploads, and the generated session key. Stop LinkBreeze before copying the folder and preserve its ownership when restoring. Keep a backup before uninstalling with **Delete data**.

LinkBreeze and its icon are distributed under the MIT license. [Upstream source and documentation](https://github.com/OmniRise/LinkBreeze/tree/v1.6.2) · [License](LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

在已安装 Docker Engine 的 TOS 7 上选择对应架构的安装包。从 TOS 桌面打开 LinkBreeze，或在可信网络访问 `http://<NAS IP>:19501`。在设置向导中创建管理员并选择主页地址，再从管理面板添加链接，在发布页核对显示。

安装卷 `/Volume<N>/DockerAppData/linkbreeze/` 下的 `linkbreeze` 文件夹保存数据库、上传文件和生成的会话密钥。请先停用应用再备份此目录，恢复时保留原属主。在选择 **删除数据** 卸载前请先保存备份。

LinkBreeze 及其图标采用 MIT 许可证。[上游文档与源代码](https://github.com/OmniRise/LinkBreeze/tree/v1.6.2) · [许可证](LICENSE) · [隐私政策](PRIVACY.md)
