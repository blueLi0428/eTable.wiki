**注意，本人使用的element-ui版本为2.3.12**
# Table Attributes（表格属性）
属性  |  说明  |  类型  |  默认值
:----------: | -------  |  :-------:  |  :-------:
name | 表格组件名，用于获取当前表格的列属性，可多个表格使用相同的名称 | String | - |
table-data  |  表格组件数据源，使用此方式则表示不需要传入data-url，也即不使用表格组件发送查询请求|
page-size | 表格组件使用分页时，手动设置每页大小 | Number | 10 |
currentPage | 表格组件使用分页时，手动指定当前页 | Number | 1 |
data-url | 表格组件内获取数据源时，绑定的后台请求地址，请求为POST方式，返回的数据源结构参见① | String | |
is-get-data | 表格组件是否自动获取数据，因部分组件需要在组件加载或者改变组件传入值时，不重新加载，故增加此参数，设置为false时，则不自动获取，若需要后续自动获取数据则需要修改组件绑定的变量值 | Boolean | true
params | 表格组件发送请求获取数据时，向后台传递的数据 | Object | |
table-column | 通过参数传递表格列属性，此参数会在使用后台列属性无参数时使用| Array | |
page-total | 设置表格组件分页显示的总条数值（会在后续版本中移除） | Number | |
height | 表格高度（不给高度，或者高度为0，那么就是自适应100%）。 如果你数据多而且高度为0或者为空，那么就会卡死，支持百分比 | String, Number | -
border  |  是否显示纵向边框  |  boolean  |  true
stripe | 是否为斑马纹 | boolean | false
fit	| 列的宽度是否自撑开 |	boolean	|	true
highlight-current-row | 是否要高亮当前行 |  boolean  | true
show-header	| 是否显示表头 |	boolean	|	true
row-key | 行数据的 Key，用来优化 Table 的渲染；在使用树形数据时（你不是树形数据表格  请不要给此属性），该属性是必填的。(注意 开启row-key 代表你当前使用的是普通的树表格跟element树表格一样。 但是同时开启use-virtual时，就是大数据树表格，具体请看实例), | String | -
empty-text | 空数据时显示的文本内容,也可以通过 slot="empty" 设置 | String	| 暂无数据
default-expand-all | 是否默认展开所有行，当 Table 包含展开行存在或者为树形表格时有效 | Boolean	|	false
expand-row-keys	|  可以通过该属性设置 Table 目前的展开行，需要设置 row-key 属性才能使用，该属性为展开行的 keys 数组。 |	Array |	—
default-sort | 默认的排序列的 prop 和顺序。它的prop属性指定默认的排序的列，order指定默认排序的顺序 | Object | order: ascending, descending	如果只指定了prop, 没有指定order, 则默认顺序是ascending
tooltip-effect | tooltip effect 属性 / 可选值： dark/light | String | dark
show-summary | 是否需要合计 |  boolean  | false
sum-text | 合计行第一列的文本 |	String | "合计"2字
indent | 展示树形数据时，树节点的缩进 | Number | 16 |
keep-selected | 复选状态下，是否保留选中项，默认不保留 | Boolean | false |
align | 对齐方式 left/center/right | String | left |
show-index | 是否展示项次 | Boolean | false |
index-fixed | index项是否默认固定展示 | Boolean | false |
show-select | 是否显示复选框，也即是判定单选表格还是复选表格 | Boolean | false |
show-expand | 树形表格是否显示可展开的按钮 | Boolean | false |
size | 表格组件大小，默认获取Cookie中的size属性值 | String | mini |
is-page | 是否做分页以及展示分页模块 | Boolean | true |
page-range | 分页范围，默认[10, 20, 30, 50, 100] | Array | -
is-edit | 当前表格是否为编辑状态，编辑状态下，当前表格的选中行可编辑，详见② | Boolean | false
is-column-edit | 是否让用户自定义列属性，也即是否可以让用户自己定义展示的列属性，以及宽度，固定列，显示否，显示顺序等属性 | Boolean | true
row-height |  use-virtual未开启的情况可以不需要，行高(必须要设置行高，如css给td给了80高度，那么你就给row-height给80，不要乱给高度，以td tr高度为准，否则会导致表格计算不正确) | Number | 60
use-virtual | 是否开启虚拟滚动 (解决大数据渲染卡顿问题)， 不开启row-key代表是个大数据表格，开启row-key代表是个大数据树型表格 | Boolean | false
big-data-checkbox | 大量数据时候（至少数据量大于3000条每页），表格存在selection选择列表时，是否开启解决全选卡顿（缓慢）问题 | Boolean | false
is-search-edit | 搜索状态下是否所有字段编辑 | Boolean | false | 
show-append-column | 是否显示追加列 | Boolean | false |
append-text | 追加列的显示名 | String | 操作 |
append-width | 追加列的宽度 | Number | 80 |
append-left | 追加列是否显示在索引列后 | Boolean | false |

# Table Function（表格事件，绑定方式与参数绑定方式一致）
事件名  |  说明  |  参数
:----------: | -------  |  :-------:
summary-method | 自定义的合计计算方法 | columns, data
span-method| 合并行或列的计算方法 | row, column, rowIndex, columnIndex
select | 当用户手动勾选数据行的 Checkbox 时触发的事件 | selection, row
select-all | 当用户手动勾选全选 Checkbox 时触发的事件 | selection
selection-change | 当选择项发生变化时会触发该事件 | selection
cell-mouse-enter | 当单元格 hover 进入时会触发该事件 | row, column, cell, event
cell-mouse-leave | 当单元格 hover 退出时会触发该事件 | row, column, cell, event
cell-click | 当某个单元格被点击时会触发该事件 | row, column, cell, event
cell-dblclick | 当某个单元格被双击击时会触发该事件 | row, column, cell, event
row-click | 当某一行被点击时会触发该事件 | row, column, event
row-db-click | 当某一行被双击时会触发该事件 | row, column, event
row-contextmenu | 当某一行被鼠标右键点击时会触发该事件 | row, column, event
header-click | 当某一列的表头被点击时会触发该事件 | column, event
header-contextmenu | 当某一列的表头被鼠标右键点击时触发该事件 | column, event
current-change | 当表格的当前行发生变化的时候会触发该事件，如果要高亮当前行，请打开表格的 highlight-current-row 属性 | currentRow, oldCurrentRow
cell-style | 当前表格的cell-style事件 | row, column, rowIndex, columnIndex
row-select-change | 当前编辑表格中下拉框change事件 | row, column, index
row-input-change | 前编辑表格中输入框、时间控件change事件 | row, column, index
row-input-input | 当前编辑表格中输入框、时间控件input事件 | row, column, index
search-icon | 当前编辑表格中输入框后search图标单击事件 | row, column, index
row-button | 非编辑状态下显示按钮的点击事件 | row, column, index
@page-changed | 分页组件当前页、每页大小改变触发 | {currentPage, pageSize, total}
@loadData | 表格数据源加载完成、数据源切换时触发 | tableData 

# Table Method（表格提供的方法，调用方式在你引用组件的页面：this.$refs.引入组件设置的refs.方法名）
方法名  |  说明  |  传入参数 | 返回
:----------: | -------  |  :-------:  |  :-------:
exportTableData | 表格组件导出，导出当前表格的数据/传入的数据 | data, fileName, isAllColumn | file |
clearSelection | 多选表格清除所有选中行 | - | - |
toggleAllSelection | 用于多选表格，切换所有行的选中状态 | - | - |
toggleRowSelection | 复选框设置选中状态 | row, bool（选中否） | - |
setCurrentRow | 单选设置某一行高亮 | row | - |
_resetTableData | 恢复数据显示为默认查询结果 | - | - |
