
## 调用说明

| 调用方式 | 调用样例                                                                   | 说明                                                           |
|--------------|------------------------------------------------------------------------|--------------------------------------------------------------|
| <li>aclnn调用</li> | <li>[test_aclnn_abs](./examples/test_aclnn_abs.cpp)</li> | <li>通过[aclnnAbs](./docs/aclnnAbs.md)接口方式调用Abs算子。</li> <br><b><li>测试案列</li><b>|
| 图模式调用 | [test_geir_abs](./examples/test_geir_abs.cpp)   | 通过[算子IR](./op_graph/abs_proto.h)构图方式调用Abs算子。 |
<table style="undefined;table-layout: fixed; width: 980px"><colgroup>
  <col style="width: 100px">
  <col style="width: 150px">
  <col style="width: 280px">
  <col style="width: 330px">
  <col style="width: 120px">
  </colgroup>
  <thead>
    <tr>
      <th>调用方式</th>
      <th>调用样式</th>
      <th>说明</th>
    </tr></thead>
  <tbody>
    <tr>
      <td><li>aclnn调用</li></td>
      <td><li><a href="./examples/test_aclnn_abs.cpp">test_aclnn_abs</a></li></li></td>
      <td><li>通过<a href="./docs/aclnnAbs.md">aclnnAbs</a>接口方式调用Abs算子。</li></ul>
                            <li>测试案例</li>
                        </ul></td>
 </tr>
    <tr>
      <td>图模式调用</td>
      <td><a href="./examples/test_geir_abs.cpp">test_geir_abs</a></td>
      <td>通过<a href="./op_graph/abs_proto.h">算子IR</a>构图方式调用Abs算子。</td>