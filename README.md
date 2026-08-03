# 台升问题单处理指南

## 38版
### Permissions.GrantIdentity 已过时
旧版本`Aras.Server.Security.Permissions.GrantIdentity`已过时，新版本使用`CCO.Permissions.GrantIdentity`代替
``` C#
// 旧版方式
Aras.Server.Security.Identity plmIdentity = Aras.Server.Security.Identity.GetByName("Aras PLM");
bool PermissionWasSet = Aras.Server.Security.Permissions.GrantIdentity(plmIdentity);
if (PermissionWasSet) Aras.Server.Security.Permissions.RevokeIdentity(plmIdentity);

// 新版方法：
// 方式1
using(CCO.Permissions.GrantIdentity(Aras.Server.Security.Identity.GetByName("Aras PLM"))){
	// ... code
}

// 方式2 配合 C#语法糖，在结束时自动调用 Dispose
using var _ = CCO.Permissions.GrantIdentity(Aras.Server.Security.Identity.GetByName("Aras PLM"));
```

### 缺失翻译
<a href="./Assets/commandbar.zip" download="导入翻译包.zip" target="_blank">📦 导入翻译包.zip</a>
<br/>
<a href="./Assets/sql执行.txt" download="Sql执行.txt" target="_blank">📦 Sql执行.txt</a>


### 方法 `cui_common_runsearch_click` 执行失败
![alt text](/Assets/images/image.png)
<br/>
> 在 `SavedSearch` 中，清空该类型的所有项目

### 页签按钮隐藏
``` javascript
var tabbar = parent.relationships.relTabbar;
// 页签ID
tabbar.selectTab("7D0BFB118CCE4B31B16129BEAD45C7E5");
var ifrm = parent.relationships.iframesCollection["7D0BFB118CCE4B31B16129BEAD45C7E5"];
var btn = ifrm.contentWindow.document.querySelector("button[data-id='itemview.relationshipcommandbar.addrow']");
if(!btn){
    // 重新执行，未找到是页签还没有加载完毕
    setTimeout(aa(), 100);
    return;
}
// 新增
ifrm.contentWindow.document.querySelector("button[data-id='itemview.relationshipcommandbar.addrow']").style.display = 'none'
// 删除
ifrm.contentWindow.document.querySelector("button[data-id='itemview.relationshipscommandbar.default.deleterow']").style.display = 'none'
```

## 代码问题
### SQL 查询
建议使用 `innovator.[表名]` 而非 `[数据库].innovator.[表名]`，
如`PLM.innovator`会限制数据库，在备份库查询时使用的会是主库而非测试库数据。 



## NOPI相关问题
### Boldweight 未定义
在新版NPOI中，`Boldweight`语法替换为：`IsBold = true`
``` C#
// 旧语法
style_font.Boldweight = (short)NPOI.SS.UserModel.FontBoldWeight.Bold;
// 新语法
style_font.IsBold = true;
```
## 文件模板未找到
``` C#
// 使用CurrentDomain.BaseDirectory 地址替换的方式，在新版Server目录地址发生了更改
System.AppDomain.CurrentDomain.BaseDirectory.Replace("Server", "Client")

// 38版修改方式
System.AppDomain.CurrentDomain.BaseDirectory.Replace("Server\\bin", "Client")
```