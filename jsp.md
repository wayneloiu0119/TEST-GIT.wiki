<!DOCTYPE HTML PUBLIC '-//W3C//DTD HTML 4.01 Transitional//EN'>
<%@ page language='java' contentType='text/html; charset=BIG5'%>

<!--
程式：XXZX0100.jsp
功能：基本EBAF練習
作者：吳誌倫
完成：
-->

<html>
<head>
<%@ include file='/html/CM/header.jsp'%>
<%@ include file='/html/CM/msgDisplayer.jsp'%>
<!--匯入外部Javascript 與 css-->

<title></title>
<link href='${cssBase}/cm.css' rel='stylesheet' type='text/css'>

<script type='text/JavaScript' src='${htmlBase}/CM/js/ajax/prototype.js'></script>
<!-- 必要 -->
<script type='text/JavaScript' src='${htmlBase}/CM/js/ajax/CSRUtil.js'></script>
<!-- 必要 -->
<script type='text/JavaScript' src='${htmlBase}/CM/js/ui/TableUI.js'></script>
<!-- 目前系統常用的表格工具 -->
<script type='text/JavaScript' src='${htmlBase}/CM/js/ui/PageUI.js'></script> 
<script type='text/JavaScript' src='${htmlBase}/CM/js/calendar.js'></script>
<script type='text/javaScript' src='${htmlBase}/CM/js/ui/LocaleDisplay.js'></script>

<script type='text/javascript'>
<%--透過 prototype 的 Event 物件監聽 onload 事件，觸發時進行 initApp()--%>
Event.observe(window, 'load', new XXZX0100().initApp);

function XXZX0100(){

	var ajaxRequest = new CSRUtil.AjaxHandler.request('${dispatcher}/XXZX_0100/');	
	<%-- TablE UI物件 --%>
	var grid;		
	var FUNC_ID = 'XXZX0100';
	
	
	/*
	<%--畫面檢核--%>
	function initValidation(){
		valid = new Validation('form1', {useTitles:false});
		valid.define( 'validate-Date-Interval' , [{ id : 'BAL_DT_S' },{ id : 'BAL_DT_E' }] );			
	}*/
	
	var actions ={
		getreqMap : function(){ 
		
		}
	};
	
	var buttons = {
		 doQuery : function(){
			ajaxRequest.post('query', {EMP_ID : $F('EMP_ID'), DIV_NO : $F('DIV_NO') },  
				function(resp){<%--success--%>
					grid.load( resp.rtnList || []);
				}
				, function(resp){<%--fail--%>
					grid.load( []);
				}
			);
		}
	};
	
	return {
	
		initApp : function() {
			<cathay:LocaleDisplay sysCode='XX' var='localeDisplay' />
			PageUI.createPageWithAllBodySubElement(
				'XXZX0100',
				'程式開發訓練',
				'新進人員模擬程式'
			);
			
			grid =  new TableUI({ 
                table: $('grid'),
                column:[
                        {header: "序號" , key:'INDEX', attrs:{width:"10%"}},//TODO
                        {header: "員工編號" , key:'EMP_ID', attrs:{width:"18%"} ,
                        render: function(record,val,sn){
                        	var a = new Element('a', { href: "javascript:;" }).update(EMP_ID);
                        	a.observe('click', function(){buttons.doHyperLink(EMP_ID)});  
                                 return a ;
                                } 
                        	 },	                         
                        {header: "員工姓名" , key:'EMP_NAME', attrs:{width:"18%"}},
                        {header: "單位" , key:'DIV_NO' , attrs:{width:"18%"}},
                        {header: "生日" , key:'BIRTHDAY', attrs:{width:"18%"}},
                        {header: "職位" , key:'POSITION', attrs:{width:"18%"} }
                        ]
                }); 	
                
			$('btn_query').observe( 'click' , buttons.doQuery );
			//$('insertBtn').observe( 'click' , buttons.doInsert );
		
			
	
			PageUI.resize();
			displayMessage();		
		}	
	};	
}	
	
</script>
</head>
<body>
<form name='form1' id='form1'>
	<table width="100%" border="0" align="center" cellpadding="0" cellspacing="1" class="tbBox2" id="funcTable">
		<tbody><tr>
				<td class="tbYellow" >員工編號</td>
				<td class="tbYellow2" >
					<input type="text" class="textBox2" size="13" maxlength="10" name="EMP_ID" id="EMP_ID" value="">
				</td>
				<td class="tbYellow" >系統代號</td>
				<td class="tbYellow2" >
					<input type="text" class="textBox2" size="13" maxlength="7" name="DIV_NO" id="DIV_NO" value="">
				</td>
				<td class="tbYellow2"  align="center">
					<input id="btn_query" type="button" class="button" value="查詢" /> 
					<input id="btn_delete" type="button" class="button" value="清除" /> 
				</td>
			</tr>
		</tbody>
	</table>
	<table id="grid" class="grid"></table>
</form>
</body>
</html>