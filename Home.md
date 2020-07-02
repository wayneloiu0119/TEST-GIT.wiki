<%-- 發送AJAX --%>
			ajaxRequest.post( 'query' , { reqMap : Object.toJSON(actions.getreqMap())},
				function(resp){
					grid.load(resp.rtnList||[]);
				},function(resp){  <%-- 查詢失敗清除先前的查詢資料 --%>		
					grid.load([]);
				}
			);	
		},
