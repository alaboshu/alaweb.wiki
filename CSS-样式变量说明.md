## CSS 样式

* theme.less 为主题配置，用户可在 DIY 编辑器中，进行修改，所见即所得
* theme.less:包括主色、背景色、10 种辅助色、4 种字体颜色、2 种边框颜色（共 18 种颜色，不允许额外添加）
* common/variable.less 为变量颜色，其他 UI 框架使用的变量，通过此文件来对应

# theme.less 定义
`
@theme-color: #e60044; // 主色

@body-bg: #ffffff; // 背景色

// 十种辅助色 
@brand: @theme-color;

@metal: #575962;

@light: #ffffff;

@accent: #00c5dc;

@focus: #9816f4;

@primary: #5867dd;

@success: #34bfa3;

@info: #36a3f7;

@warning: #ffb822;

@danger: #f4516c;`



// 四种字体颜色   (可通过DIY来更改）

@text-primary: #303133; // 主要文字

@text-regular: #606266; // 常规文字

@text-secondary: #909399; // 次要文字

@text-placeholder: #dcdfe6; // 占位文字


// 边框颜色

@border-base : #dcdfe6; // 一级边框

@border-light : #f2f6fc; // 二级边框


