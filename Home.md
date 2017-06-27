===== 企业客户 - 获取全部收货方 =====
** 用于运单开单时收货方下拉框的显示 **
^请求地址^/ship/receipt/query_all_by_shipid^
^请求示例^user_id=lpUser001&company_id=lanpeiZJWM&cs_id=9fe0186b-bdc1-44f5-b8bd-aa34ec20b661&keyword=^
**  **
^请求参数^类型^是否非空^说明^
| user_id | String | 是 | 用户ID |
| company_id | String | 是 | 企业ID |
| cs_id | String | 否 | 企业客户ID |
| keyword | String | 否 | 关键字 |
| receipt_area_code| String | 否 | 地区编码 |
^请求参数^类型^是否非空^说明^
| result | String | 是 | 结果标识 |
| resultInfo | String | 是 | 返回消息 |
| resultObj | Object | 是 | 返回数据 |
| └ cs_receipt_id | String | 否 | 客户收货信息ID |
| └ cs_id | String | 否 | 企业客户ID |
| └ company_id | String | 否 | 企业ID |
| └ receipt_company | String | 否 | 收货方(组合唯一) |
| └ receipt_mobile | String | 否 | 收货联系人电话(组合唯一) |
| └ receipt_username | String | 否 | 收货联系人姓名 |
| └ receipt_address | String | 否 | 收货联系地址详细 |
| └ receipt_area_code | String | 否 | 收货联系地址省市县编码 |
| └ receipt_area | String | 否 | 收货联系地址省市县 |
| └ is_del | String | 否 | 是否删除 |
| └ modify_user_id | String | 否 | 创建/修改人 |
| └ modify_time | String | 否 | 创建/修改时间 |
^返回参数示例^
JSON
	{
	  "result": "1",
	  "resultInfo": "操作成功",
	  "resultObj": [
	    {
	      "receipt_username": "冰哥",
	      "cs_id": "9fe0186b-bdc1-44f5-b8bd-aa34ec20b661",
	      "receipt_address": "column_index",
	      "cs_receipt_id": "c3f6f549-45eb-4259-ab05-b39f5e90791c",
	      "company_id": "lanpeiZJWM",
	      "receipt_area_code": "350702",
	      "modify_time": "2017-06-06 16:03:53",
	      "receipt_area": "福建南平",
	      "is_del": "N",
	      "receipt_company": "ttt",
	      "receipt_mobile": "15059482463",
	      "modify_user_id": "lpUser001"
	    }
	  ],
	  "bizResult": null,
	  "bizResultInfo": null
	}

