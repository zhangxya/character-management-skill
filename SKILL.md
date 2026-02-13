---
name: "character-management"
description: "管理特征信息，包括批量创建、更新和启用特征等操作。当用户需要管理特征时调用。"
---

# 特征管理技能

## 功能概述

此技能用于帮助用户管理特征信息，包括批量创建或更新特征、批量启用已停用的特征等操作。特征是系统中重要的业务元素，用于描述和分类业务对象的属性。

## 核心功能

### 1. 批量创建/更新特征
- 支持批量创建新特征
- 支持批量更新已有特征
- 支持多语言特征名称
- 支持多种特征数据类型

### 2. 批量启用特征
- 支持批量启用已停用的特征
- 支持对已启用的特征重复启用

### 3. 特征类型支持
- 文本、数值、整型、布尔类型
- 基础档案、自定义档案（单选/多选）
- 日期、时间、日期时间
- 链接、图片、附件
- 电话、邮件、枚举类型

## 接口概览

### 批量保存特征接口
- **方法**: `batchSaveCharacters`
- **功能**: 批量创建或更新特征信息
- **参数**: `List<CharacterSaveDTO>`
- **返回**: `CharacterSaveResultDTO`

### 批量启用特征接口
- **方法**: `batchUnStopCharacters`
- **功能**: 批量启用已停用的特征
- **参数**: `List<String>`（特征编码集合）
- **返回**: `CharacterSaveResultDTO`

## 特征数据类型

| 编码 | 类型 |
|------|------|
| 0 | 文本 |
| 1 | 数值 |
| 16 | 数值范围值 |
| 2 | 整型 |
| 4 | 布尔类型 |
| 5 | 基础档案 |
| 6 | 自定义档案 |
| 17 | 基础档案（多选） |
| 18 | 自定义档案（多选） |
| 7 | 日期 |
| 8 | 时间 |
| 9 | 日期时间 |
| 10 | 链接 |
| 11 | 图片 |
| 12 | 附件 |
| 14 | 电话 |
| 15 | 邮件 |
| 3 | 枚举类型 |

## 特征参照展示方式

| 编码 | 方式 |
|------|------|
| 0 | 下拉模式 |
| 1 | 弹出模式 |

## 特征UI模板显示方式

| 编码 | 方式 |
|------|------|
| true | 默认隐藏 |
| false | 默认显示 |

## 使用示例

### 示例1：批量创建特征

**请求示例**：
```json
[
  {
    "code": "test102990",
    "name": {
      "zh_CN": "测试特征1"
    },
    "dataType": "0",
    "length": "255",
    "_status": "Insert",
    "org": "666666",
    "isMulLang": true,
    "characterClass_code": "12312",
    "uiHide": true
  },
  {
    "code": "test102991",
    "name": {
      "zh_CN": "测试特征2"
    },
    "dataType": "5",
    "refDocCode": "productcenter.aa_merchantinvoiceref",
    "refDocDomain": "productcenter",
    "refDocName": "发票信息",
    "refDocURI": "aa.merchant.AgentInvoice",
    "refRetFieldName": "title",
    "refRetFieldCode": "发票抬头",
    "length": "255",
    "precision": "0",
    "referShowType": "1",
    "_status": "Insert",
    "refRetAttrCode": "title",
    "org": "666666",
    "isMulLang": true
  }
]
```

**返回示例**：
```json
{
  "count": 2,
  "successCount": 2,
  "failCount": 0,
  "message": [],
  "infos": [
    {
      "code": "test102990",
      "name": {
        "zh_CN": "测试特征1"
      },
      "isMulLang": true,
      "characterClass_code": "12312",
      "dataType": 0,
      "length": 255,
      "uiHide": true,
      "org": "666666"
    },
    {
      "code": "test102991",
      "name": {
        "zh_CN": "测试特征2"
      },
      "dataType": 5,
      "refDocCode": "productcenter.aa_merchantinvoiceref",
      "refDocName": "发票信息",
      "refDocURI": "aa.merchant.AgentInvoice",
      "refDocDomain": "productcenter",
      "refRetAttrCode": "title",
      "refRetFieldName": "title",
      "refRetFieldCode": "发票抬头",
      "org": "666666"
    }
  ],
  "failInfos": []
}
```

### 示例2：批量启用特征

**请求示例**：
```json
["test1029", "test1029_1", "test1029_2"]
```

**返回示例**：
```json
{
  "count": 3,
  "successCount": 3,
  "failCount": 0,
  "message": [],
  "infos": [
    "test1029",
    "test1029_1",
    "test1029_2"
  ],
  "failInfos": []
}
```

## 常见问题

### 特征编码重复
- **问题**: 创建特征时提示编码已存在
- **原因**: 特征在租户下编码唯一
- **解决方法**: 使用不同的特征编码，或接受系统自动转为更新操作

### 特征启用失败
- **问题**: 启用特征时失败
- **原因**: 特征编码不存在
- **解决方法**: 检查特征编码是否正确，确保特征已存在

### 批量操作超时
- **问题**: 批量操作时出现超时
- **原因**: 批量操作的数据量过大
- **解决方法**: 减少每次批量操作的数量，分批进行操作

### 档案类型特征创建失败
- **问题**: 创建档案类型特征时失败
- **原因**: 缺少必要的参照信息
- **解决方法**: 确保提供完整的参照信息，包括refDocCode、refDocName、refDocURI、refDocDomain、refRetAttrCode等字段

## 最佳实践

1. **特征编码规范**：使用有意义的编码，遵循系统编码规范
2. **批量操作大小**：建议每次批量操作控制在合理范围，避免超时
3. **多语言支持**：如果需要多语言支持，确保正确设置isMulLang为true
4. **档案类型特征**：创建档案类型特征时，确保提供完整的参照信息
5. **幂等性**：利用接口的幂等性，重复调用不会产生副作用

## 接口详细信息

### 批量保存特征接口

#### 方法签名
```java
CharacterSaveResultDTO batchSaveCharacters(List<CharacterSaveDTO> characterSaveDTOList)
```

#### CharacterSaveDTO 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | String | 特征编码，必填 |
| `name` | Map<String, String> | 名称（支持多语，key 为语种，如"zh_cn"），必传 |
| `isMulLang` | Boolean | 是否多语，必传 |
| `alias` | String | 特征别名 |
| `comment` | String | 备注 |
| `characterClass_code` | String | 特征分类编码 |
| `dataType` | Integer | 特征类型，必传，可参考特征数据类型枚举 |
| `refDocCode` | String | 参照编码，档案类型特征必传 |
| `refDocName` | String | 参照名称，档案类型特征必传 |
| `refDocURI` | String | 参照 URI，档案类型特征必传 |
| `refDocDomain` | String | 参照领域，档案类型特征必传 |
| `refRetAttrCode` | String | 参照返回字段编码，档案类型特征必传 |
| `refRetFieldName` | String | 参照返回字段编码（名称），档案类型特征必传 |
| `refRetFieldCode` | String | 参照返回字段名称（编码），档案类型特征必传 |
| `referShowType` | String | 参照展示方式，档案类型特征必传，可参考参照展示方式枚举 |
| `controlType` | String | 组件类型 |
| `enumType` | String | 枚举 ID，枚举类型特征必传 |
| `enumCode` | String | 枚举编码，枚举类型特征必传 |
| `precision` | Integer | 精度，数值类型特征必传 |
| `length` | String | 录入长度（不传的话默认最大 255） |
| `unit` | String | 计量单位 ID，数值、数值范围值、整型类型特征必传 |
| `unit_name` | String | 计量单位名称，数值、数值范围值、整型类型特征必传 |
| `uiHide` | boolean | UI模板显示方式，必传，可参考UI模板显示方式枚举 |
| `source` | String | 来源（建议填上，用于排查特征来源） |
| `org` | String | 组织 ID（默认`666666`） |
| `_status` | String | 数据状态，必传，建议传`Insert` |

#### 返回体: CharacterSaveResultDTO

| 字段 | 类型 | 说明 |
|------|------|------|
| `count` | int | 本次处理总数量 |
| `successCount` | int | 成功数量 |
| `failCount` | int | 失败数量 |
| `message` | List<Object> | 失败的报错信息 |
| `infos` | List<Object> | 成功明细 |
| `failInfos` | List<Object> | 失败明细 |

### 批量启用特征接口

#### 方法签名
```java
CharacterSaveResultDTO batchUnStopCharacters(List<String> characterCodes)
```

#### 参数说明
| 参数 | 类型 | 说明 |
|------|------|------|
| `characterCodes` | List<String> | 特征编码集合 |

#### 返回体: CharacterSaveResultDTO

同上：`count`、`successCount`、`failCount`、`message`、`infos`、`failInfos`。

## 代码示例

### Java 代码示例

```java
// 批量创建特征
@Autowired
private ICharaterService charaterService;

public void batchCreateCharacters() {
    // 准备特征数据
    List<CharacterSaveDTO> characterSaveDTOList = new ArrayList<>();
    
    // 创建文本类型特征
    CharacterSaveDTO textCharacter = new CharacterSaveDTO();
    textCharacter.setCode("test_text_char");
    Map<String, String> textName = new HashMap<>();
    textName.put("zh_CN", "测试文本特征");
    textName.put("en_US", "Test Text Character");
    textCharacter.setName(textName);
    textCharacter.setIsMulLang(true);
    textCharacter.setDataType(0); // 文本类型
    textCharacter.setLength("100");
    textCharacter.setOrg("666666");
    textCharacter.set_status("Insert");
    textCharacter.setUiHide(false);
    
    characterSaveDTOList.add(textCharacter);
    
    // 创建数值类型特征
    CharacterSaveDTO numberCharacter = new CharacterSaveDTO();
    numberCharacter.setCode("test_number_char");
    Map<String, String> numberName = new HashMap<>();
    numberName.put("zh_CN", "测试数值特征");
    numberName.put("en_US", "Test Number Character");
    numberCharacter.setName(numberName);
    numberCharacter.setIsMulLang(true);
    numberCharacter.setDataType(1); // 数值类型
    numberCharacter.setPrecision(2);
    numberCharacter.setLength("10");
    numberCharacter.setUnit("1");
    numberCharacter.setUnit_name("个");
    numberCharacter.setOrg("666666");
    numberCharacter.set_status("Insert");
    numberCharacter.setUiHide(false);
    
    characterSaveDTOList.add(numberCharacter);
    
    // 调用接口
    CharacterSaveResultDTO result = charaterService.batchSaveCharacters(characterSaveDTOList);
    
    System.out.println("处理总数: " + result.getCount());
    System.out.println("成功数量: " + result.getSuccessCount());
    System.out.println("失败数量: " + result.getFailCount());
    
    if (!result.getFailInfos().isEmpty()) {
        System.out.println("失败明细: " + result.getFailInfos());
    }
}

// 批量启用特征
public void batchEnableCharacters() {
    List<String> characterCodes = Arrays.asList(
        "test_text_char",
        "test_number_char"
    );
    
    CharacterSaveResultDTO result = charaterService.batchUnStopCharacters(characterCodes);
    
    System.out.println("处理总数: " + result.getCount());
    System.out.println("成功数量: " + result.getSuccessCount());
    System.out.println("失败数量: " + result.getFailCount());
    
    if (!result.getFailInfos().isEmpty()) {
        System.out.println("失败明细: " + result.getFailInfos());
    }
}
```

### cURL 示例

```bash
# 批量创建特征
curl -X POST "http://localhost:8080/character/service/batchSaveCharacters" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "code": "test_text_char",
      "name": {
        "zh_CN": "测试文本特征"
      },
      "isMulLang": true,
      "dataType": 0,
      "length": "100",
      "org": "666666",
      "_status": "Insert",
      "uiHide": false
    },
    {
      "code": "test_number_char",
      "name": {
        "zh_CN": "测试数值特征"
      },
      "isMulLang": true,
      "dataType": 1,
      "precision": 2,
      "length": "10",
      "unit": "1",
      "unit_name": "个",
      "org": "666666",
      "_status": "Insert",
      "uiHide": false
    }
  ]'

# 批量启用特征
curl -X POST "http://localhost:8080/character/service/batchUnStopCharacters" \
  -H "Content-Type: application/json" \
  -d '["test_text_char", "test_number_char"]'
```

## 总结

特征管理技能提供了便捷的特征管理功能，支持批量创建、更新和启用特征。通过合理使用这些功能，可以有效地管理系统中的特征信息，为业务对象提供丰富的属性描述能力。

使用此技能时，应注意特征编码的唯一性，确保提供完整的必要信息，并合理控制批量操作的大小，以获得最佳的操作效果。