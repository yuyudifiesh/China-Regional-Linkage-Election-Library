# China-Regional-Linkage-Election-Library
中华人民共和国行政区划省市区乡（镇/县）四级联动地址选择库。    
Administrative Division Address Selection Database of the People's Republic of China, covering four levels: province, city, district, and township (town/county).

## 通过 URL 接入
> Access the front end via an online URL.

在页面中加入四个 `select`，并引入 `v1.js`：    
Add four `select` elements to the page and include `v1.js`:

```txt
https://yuyudifiesh.github.io/China-Regional-Linkage-Election-Library/v1.js
```

```html
<select id="province"></select>
<select id="city"></select>
<select id="county"></select>
<select id="town"></select>
<script src="https://yuyudifiesh.github.io/China-Regional-Linkage-Election-Library/v1.js"></script>
```

引入脚本后自动初始化，不需要编写初始化代码。    
After the script is included, it initializes automatically; no initialization code needs to be written.

| select id | 层级（Level） |
| --- | --- |
| `province` | 省份（Province） |
| `city` | 城市（City） |
| `county` | 区县（County）|
| `town` | 乡镇（Town） |

## 方法调用
> Method invocation

| 方法（Method） | 返回值（Return Value） | 用途（Purpose） |
| --- | --- | --- |
| `RegionPicker.getValue()` | `string[]` | 获取当前选中的名称（Get the currently selected names） |
| `RegionPicker.getPath()` | `{ name, level }[]` | 获取带层级的选中路径（Get the selected path with levels） |
| `RegionPicker.setValue(names)` | — | 按名称数组回填选择（Populate the selection from an array of names） |
| `RegionPicker.reset()` | — | 清空全部选择（Clear all selections） |
| `RegionPicker.onChange(fn)` | `function` | 注册变化回调；返回取消注册函数（Register a change callback; returns an unregister function） |
| `RegionPicker.getData()` | `object \| null` | 获取内置数据（Get the built-in data） |

## 示例
> Example

```javascript
// Read (读取)
const names = RegionPicker.getValue();
const path = RegionPicker.getPath();

// Populate (回填)
RegionPicker.setValue(["北京市", "市辖区", "东城区", "东华门街道"]);

// Listen and unlisten (监听与取消监听)
const off = RegionPicker.onChange(function (names, path) {
  console.log(names, path);
});
off();

// Reset (重置)
RegionPicker.reset();

// Get data (获取数据)
const data = RegionPicker.getData();
```
