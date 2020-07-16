package com.cathay.xx.zx.batch;

import java.io.File;
import java.io.FileWriter;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.List;
import java.util.Map;

import org.apache.commons.lang.ObjectUtils;
import org.apache.log4j.Logger;


import com.cathay.common.exception.DataNotFoundException;
import com.cathay.common.exception.ErrorInputException;
import com.cathay.common.exception.ModuleException;
import com.cathay.common.util.DATE;
import com.cathay.common.util.batch.BatchProcesser;
import com.cathay.common.util.batch.CountManager;
import com.cathay.common.util.batch.ErrorHandler;
import com.cathay.common.util.batch.ErrorLog;

import com.cathay.common.util.batch.GroupHandler;
import com.cathay.xx.module.XX_BatchBean;
import com.igsapp.db.BatchQueryDataSet;
import com.igsapp.db.BatchUpdateDataSet;
import com.igsapp.db.DBException;

/**
 * 
 * @author i9300604
 * @since 2020/07/16
 * @劉哲維
 */
public class XXTP_B100_LevelBreak extends XX_BatchBean { // 繼承BatchBean

	/** log */
	private static Logger log = Logger.getLogger(XXTP_B100_LevelBreak.class);

	/** 作業名稱 */
	private static final String JOB_NAME = "JAXXDA001";

	/** 程式名稱 */
	private static final String PROGRAM = "XXTP_B100";

	/** 業務別 */
	private static final String BUSINESS = "XX";

	/** 次系統名稱 */
	private static final String SUBSYSTEM = "TP";

	/** 執行週期 */
	private static final String PERIOD = "日";

	/** 設為 true 由父類別計數及寫錯誤訊息, false 請使用 ErrorLog 及CountManager 自行寫錯誤訊息及計數 */
	private static final boolean isAUTO_WRITELOG = false;

	private static final String INPUT_COUNT = "輸入件數";

	private static final String ERROR_COUNT = "錯誤件數";

	private static final String OUTPUT_COUNT = "輸出件數";

	private static final String TABLE_B_OUTPUT_COUNT = "TABLE_B輸出件數";

	private static final String TABLE_C_OUTPUT_COUNT = "TABLE_C輸出件數";
	
	 //執行類型
    private String EXEC_TYPE = "";
    //錯誤訊息
    private String ERR_MSG;

	/**
	 <pre>
SELECT EMP_ID,
       EMP_NAME,
  	   DIV_NO,
  	   BIRTHDAY,
  	   POSITION,
  	   UPDT_ID,
  	   UPDT_DATE,
  	   OP_STATUS,
  	   FLOW_NO 
  FROM DBXX.DTXXTP01 
       ORDER BY DIV_NO 
  with ur
       <pre>
	 */
	// 搜尋A_TABLE
	private static final String SQL_QUERY = "com.cathay.xx.zx.batch.XXTP_B100.SQL_levelbreak_batch";

	/**
	  <pre>
INSERT 
  INTO DBXX.DTXXTP01_BAK
       (EMP_ID,
       DIV_NO,
       EMP_NAME,
       BIRTHDAY, 
       POSITION, 
       UPDT_ID, 
       UPDT_DATE, 
       OP_STATUS, 
       FLOW_NO )
VALUES (':EMP_ID', 
 	   ':DIV_NO', 
 	   ':EMP_NAME', 
 	   ':BIRTHDAY', 
 	   ':POSITION', 
 	   ':UPDT_ID', 
 	   ':UPDT_DATE', 
 	   ':OP_STATUS', 
 	   ':FLOW_NO')
 	   <pre>
	 */
	// 新增資料 A_TABLE 到 B_TABLE
	private static final String SQL_INSERT_TABLE_B = "com.cathay.xx.zx.batch.XXTP_B100.Insert_batch";

	/**
	  <pre>
INSERT 
  INTO DBXX.DTXXTP01_BAK2
       (EMP_ID,
       DIV_NO,
       EMP_NAME,
       BIRTHDAY, 
       POSITION, 
       UPDT_ID, 
       UPDT_DATE, 
       OP_STATUS, 
       FLOW_NO )
VALUES (':EMP_ID', 
 	   ':DIV_NO', 
 	   ':EMP_NAME', 
 	   ':BIRTHDAY', 
 	   ':POSITION', 
 	   ':UPDT_ID', 
 	   ':UPDT_DATE', 
 	   ':OP_STATUS', 
 	   ':FLOW_NO')
 	   <pre>
	 */
	// 新增資料 A_TABLE 到 B_TABLE
	private static final String SQL_INSERT_TABLE_C = "com.cathay.xx.zx.batch.XXTP_B100.Insert_table_c_batch";
	
	//查詢物件
	private BatchQueryDataSet bqds;
	//新增至TABLE_B 物件
	private BatchUpdateDataSet buds_INSERT_TABLE_B;
	//新增至TABLE_C 物件
	private BatchUpdateDataSet buds_INSERT_TABLE_C;
	
	 //是否執行成功 
    private boolean EXEC_SUCCESS = true;

	/** 和父類別共用之錯誤訊息記錄物件 */
	private ErrorLog errorLog;

	/** 計數器 */
	private CountManager countManager;

	/** 依錯誤的層級取得錯誤的資料 */
	private ErrorHandler errorHandler;

	/** 同一批次多個 table 異動 , 移除錯誤的資料 , 並將正確的資料寫入 */
	private GroupHandler groupHandler;

	/** 重新執行 */
	private BatchProcesser batchProcesser;

	private StringBuffer sbf;

	private static final String tableNameTABLE_A = "來源檔（TABLE_A）";

	private static final String tableNameTABLE_B = "備份檔（TABLE_B）";

	private static final String actionNameByInsert = "新增B";

	private static final String actionNameByInsertC = "新增C";

	/** Log4j是否為Debug模式 */
	private boolean isDebug = log.isDebugEnabled();

	public XXTP_B100_LevelBreak() throws Exception {

		// 設定父類別的建構子,傳入 true 由父類別計數及寫錯誤訊息
		super(JOB_NAME, PROGRAM, BUSINESS, SUBSYSTEM, PERIOD, log,
				isAUTO_WRITELOG);

		// 錯誤訊息記錄物件
		countManager = new CountManager(JOB_NAME, PROGRAM, BUSINESS, SUBSYSTEM,
				PERIOD);
		//錯誤訊息記錄物件
		errorLog = new ErrorLog(JOB_NAME, PROGRAM, BUSINESS, SUBSYSTEM);
		 //依錯誤層級取錯誤資料的物件
		errorHandler = new ErrorHandler();
		//連結字串
		sbf = new StringBuffer();

		groupHandler = new GroupHandler();
		batchProcesser = new BatchProcesser();

		initCountManager();
		
		bqds = getBatchQueryDataSet(); // 產生查詢的物件
		
		buds_INSERT_TABLE_B = getBatchUpdateDataSet();
		
		buds_INSERT_TABLE_C = getBatchUpdateDataSet(buds_INSERT_TABLE_B);
		
		
	}
	
    /**
	 * 執行批次作業
	 * @param args[]
	 * @throws Exception
	 */
    public void execute(String args[]) throws Exception { //執行批次作業      
    	
    	try {
    		//傳入參數檢核
			this.checkArgs(args);
			
			//查詢將要寫入的資料檔
			this.doQuery();
			
    		//執行備份以及寫入檔案
			this.doInsert();
				
    	} catch (Exception e) {
			setExitCode(ERROR);
            String errMsg = "執行時發生錯誤";
            log.fatal(errMsg, e);
            errorLog.addErrorLog(errMsg, e);
		}finally{
			log.fatal(countManager); // 除錯
			if (countManager != null) {
				countManager.writeLog(); // 寫入件數記錄檔
			}
			// 關閉所有的連線
			if (bqds != null) {
				bqds.close();
			}
			if (buds_INSERT_TABLE_B != null) {
				buds_INSERT_TABLE_B.close();
			}
			if (buds_INSERT_TABLE_C != null) {
				buds_INSERT_TABLE_C.close();
			}
			printExitCode(getExitCode()); // 回傳給 Control_M 的訊息代碼 , 程式終止
		}
	
    }

    private void doQuery() throws Exception {
		
		try {
			
			log.fatal("==================== QUERY_STR_TIME = "+ DATE.getDBTimeStamp()); // TODO

			searchAndRetrieve(bqds, SQL_QUERY);
			
			log.fatal("==================== QUERY_END_TIME = "+ DATE.getDBTimeStamp()); // TODO
			
			countManager.addCountNumber(INPUT_COUNT, getInputCount()); // 設定輸出件數
			
			if(countManager.getCountNumber(INPUT_COUNT) == 0){
				throw new DataNotFoundException("查無資料");
			}
			
		}catch(DataNotFoundException dnfe){
			log.fatal(dnfe.getMessage(), dnfe);
			errorLog.addErrorLog(dnfe.getMessage(), dnfe.getMessage());
		} catch (Exception e) {
			String memo = "查詢錯誤";
			log.fatal(memo, e);
			errorLog.addErrorLog(memo, e);
			 EXEC_SUCCESS = false;
			int errorCount = errorLog.getErrorCountAndWriteErrorMessage();
			countManager.addCountNumber(ERROR_COUNT, errorCount);
			throw e;
		}
		
	}

	private void doInsert() throws Exception { 
				
		
		
//		//執行日期
   		Date date = new Date();
   		SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
   		String today = sdf.format(date);
   		//判斷資料夾是否存在，不存在則建立
   		File page =new File("D:\\Practice_00_view\\XX_SRC\\XXWeb\\JavaSource\\com\\cathay\\xx\\tp\\bak");
   		if(!page.exists() && !page.isDirectory()){
   			page.mkdir();
   		}
   		//檔案路徑
   		File file = new File("D:\\Practice_00_view\\XX_SRC\\XXWeb\\JavaSource\\com\\cathay\\xx\\tp\\bak\\人員檔備份_"+ today + ".txt");
   		file.createNewFile();
   		FileWriter fw = new FileWriter(file);
   	    // 錯誤檔案路徑
   		File file2 = new File("D:\\Practice_00_view\\XX_SRC\\XXWeb\\JavaSource\\com\\cathay\\xx\\tp\\bak\\錯誤檔備份_"+ today + ".txt");
   		file.createNewFile();
   		FileWriter fw2 = new FileWriter(file2);
   		fw.write("====== 備份開始 ======");
   		
		try {
	
			buds_INSERT_TABLE_B.preparedBatch(SQL_INSERT_TABLE_B);
			buds_INSERT_TABLE_C.preparedBatch(SQL_INSERT_TABLE_C);
			int countByInsertTABLE_B = 0;
			int countByInsertTABLE_C = 0;
			int outputCoun = 0;

			for (prepareFetch(); fetchData(bqds); goNext()) { // 分批執行

				log.fatal("==================== INSERT_STR_TIME = "
						+ DATE.getDBTimeStamp()); // TODO

				try {

					buds_INSERT_TABLE_B.beginTransaction(); // 分批交易開始
					
					String DIV_NO = "";
					Boolean isFirst = true;
					// 逐筆處理
					while (bqds.next()) {
						
						//
						if(isFirst){
							//第一筆處理
							isFirst = false;
							DIV_NO = ObjectUtils.toString(bqds.getField("DIV_NO"));
							groupHandler.begin();
							setBuds_INSERT_TABLE_B_Fields();
							buds_INSERT_TABLE_B.addBatch();
							groupHandler.joinGroup(SQL_INSERT_TABLE_B);
							setBuds_INSERT_TABLE_C_Fields();
							buds_INSERT_TABLE_C.addBatch();
							groupHandler.joinGroup(SQL_INSERT_TABLE_C);
							groupHandler.end();
							
						}else if(DIV_NO.equals(bqds.getField("DIV_NO"))){
							//同組執行
							setBuds_INSERT_TABLE_B_Fields();
							buds_INSERT_TABLE_B.addBatch();
							groupHandler.joinGroup(SQL_INSERT_TABLE_B);
							setBuds_INSERT_TABLE_C_Fields();
							buds_INSERT_TABLE_C.addBatch();
							groupHandler.joinGroup(SQL_INSERT_TABLE_C);
							groupHandler.end();	
						}else{
							//執行
							countByInsertTABLE_B = executeBatchByBatchUpdateDataSet(
									actionNameByInsert, buds_INSERT_TABLE_B,
									SQL_INSERT_TABLE_B, tableNameTABLE_B,
									ErrorHandler.DATA_NOT_FOUND_FAIL_DUPLICATE_FAIL);
							
							countByInsertTABLE_C = executeBatchByBatchUpdateDataSet(
									actionNameByInsertC, buds_INSERT_TABLE_C,
									SQL_INSERT_TABLE_C, tableNameTABLE_A,
									ErrorHandler.DATA_NOT_FOUND_FAIL_DUPLICATE_FAIL);
							groupHandler.displayRevomeIndex();
							//下一組執行
							DIV_NO = ObjectUtils.toString(bqds.getField("DIV_NO"));
							groupHandler.begin();
							setBuds_INSERT_TABLE_B_Fields();
							buds_INSERT_TABLE_B.addBatch();
							groupHandler.joinGroup(SQL_INSERT_TABLE_B);
							setBuds_INSERT_TABLE_C_Fields();
							buds_INSERT_TABLE_C.addBatch();
							groupHandler.joinGroup(SQL_INSERT_TABLE_C);
							groupHandler.end();
						}
					}// while loop end



					// 若沒有錯誤的 index 存在
					if (groupHandler.isSuccess()) {

						buds_INSERT_TABLE_B.endTransaction();

						int outputCount = countByInsertTABLE_B + countByInsertTABLE_C;

						countManager.addCountNumber(OUTPUT_COUNT, outputCount);
						countManager.addCountNumber(TABLE_B_OUTPUT_COUNT,
								countByInsertTABLE_B);
						countManager.addCountNumber(TABLE_C_OUTPUT_COUNT,
								countByInsertTABLE_C);
						
						
//						fw.write("分批數量: " + outputCount + " \r\n ");
//   						for (int i = 0; i < buds_INSERT_TABLE_B.getBatchCount(); i++) {
//   							String oneLineInfo = buds_INSERT_TABLE_B.getBatchMapsArray()
//   									.get(i).toString();
//   							oneLineInfo = oneLineInfo.substring(1,
//   									oneLineInfo.length() - 1);
//   							fw.write("i = " + i + ": \t");
//   							fw.write(oneLineInfo);
//   							fw.write("\r\n");
//                    }

						// 若有錯誤的 index 存在
					} else {

						setExitCode(ERROR);

						buds_INSERT_TABLE_B.rollbackTransaction();

						buds_INSERT_TABLE_B.beginTransaction();

						int reDocountByInsertTABLE_B = reDoBatchByBatchUpdateDataSet(
								buds_INSERT_TABLE_B, SQL_INSERT_TABLE_B);

						int reDocountByInsertTABLE_C = reDoBatchByBatchUpdateDataSet(
								buds_INSERT_TABLE_C, SQL_INSERT_TABLE_C);

						buds_INSERT_TABLE_B.endTransaction();

						int outputCount = reDocountByInsertTABLE_B
								+ reDocountByInsertTABLE_C;

						countManager.addCountNumber(OUTPUT_COUNT, outputCount);
						countManager.addCountNumber(TABLE_B_OUTPUT_COUNT,
								reDocountByInsertTABLE_B);
						countManager.addCountNumber(TABLE_C_OUTPUT_COUNT,
								reDocountByInsertTABLE_C);
						
						
//						fw2.write("分批數量: " + outputCount + " \r\n ");
//   						for (int i = 0; i < buds_INSERT_TABLE_B.getBatchCount(); i++) {
//   							String oneLineInfo = buds_INSERT_TABLE_B.getBatchMapsArray()
//   									.get(i).toString();
//   							oneLineInfo = oneLineInfo.substring(1,
//   									oneLineInfo.length() - 1);
//   							fw2.write("i = " + i + ": \t");
//   							fw2.write(oneLineInfo);
//   							fw2.write("\r\n");
//					}
					}

				} catch (Exception e) { // 若執行過程中發生異常狀況
					buds_INSERT_TABLE_B.rollbackTransaction(); // 回復整批的作業
					setExitCode(ERROR); // 設定預定回傳給Control_M的訊息 , 請依需求調整
					log.fatal("資料備份失敗 人員ID："+ bqds.getField("EMP_ID"), e);
					EXEC_SUCCESS = false;
					errorLog.addErrorLog("執行有誤", e);
					fw2.write("資料備份失敗 人員ID："+ bqds.getField("EMP_ID"));
					throw e; // 若發生錯誤則程式碼終止

				} finally {

					groupHandler.clear();
					// 寫出錯誤件數記錄檔 , 每一批執行一次
					int errorCount = errorLog
							.getErrorCountAndWriteErrorMessage();
					// 紀錄錯誤件數
					countManager.addCountNumber(ERROR_COUNT, errorCount);

				}

				log.fatal("==================== INSERT_END_TIME = "
						+ DATE.getDBTimeStamp()); // TODO

			} // for loop end
			
		} catch (Exception e) {
			setExitCode(ERROR); // 設定預定回傳給Control_M的訊息 , 請依需求調整
			log.fatal("執行時發生錯誤", e);

		} finally {
			//關閉檔案
			fw.flush();
			fw.close();
			fw2.flush();
			fw2.close();
		}
	}
    
    /**
     * 傳入參數檢核
     * @param  args 傳入參數
     * @throws Exception
     */
    private void checkArgs(String[] args) throws ErrorInputException {
        // 檢核
        ErrorInputException eie = null;
        
        if (args == null || args.length <= 0) {
        	EXEC_TYPE = "0";      //不傳預設為0
        	log.fatal("無傳入參數");
        	log.fatal("更新種類:" + EXEC_TYPE );
        	return;
        } else {
            if (args.length > 0) {
                EXEC_TYPE = args[0];
                if (!EXEC_TYPE.matches("0|1|2|3")) {
                    ERR_MSG = "傳入參數需為0或1或2或3： " + EXEC_TYPE;
                    log.fatal(ERR_MSG);
                    eie = formatErrMsg(eie, ERR_MSG);
                }
            }
        }
        
        if (eie != null) {
            throw eie;
        }

        log.fatal("有傳入參數");
        log.fatal("執行類型：" + EXEC_TYPE);
    } 

	// *********************************************** Private Method
	// ************************************************/
	/**
	 * 初始計數
	 * 
	 * @throws ModuleException
	 */
	private void initCountManager() throws ModuleException {

		countManager.createCountType("START");
		countManager.writeLog();
		countManager.clearCountTypeAndNumber();
		countManager.createCountType(INPUT_COUNT);
		countManager.createCountType(ERROR_COUNT);
		countManager.createCountType(OUTPUT_COUNT);

		countManager.createCountType(TABLE_B_OUTPUT_COUNT);
		countManager.createCountType(TABLE_C_OUTPUT_COUNT);

	}

	/**
	 * 設定傳入新增備份檔（TABLE_B）之參數
	 * 
	 * @param DTAKK035Map
	 */
	private void setBuds_INSERT_TABLE_B_Fields() {

		buds_INSERT_TABLE_B.setField("EMP_ID", bqds.getField("EMP_ID"));

		buds_INSERT_TABLE_B.setField("DIV_NO", bqds.getField("DIV_NO"));

		buds_INSERT_TABLE_B.setField("EMP_NAME", bqds.getField("EMP_NAME"));

		buds_INSERT_TABLE_B.setField("BIRTHDAY", bqds.getField("BIRTHDAY"));

		buds_INSERT_TABLE_B.setField("POSITION", bqds.getField("POSITION"));

		buds_INSERT_TABLE_B.setField("UPDT_ID", bqds.getField("UPDT_ID"));

		buds_INSERT_TABLE_B.setField("UPDT_DATE", bqds.getField("UPDT_DATE"));

		buds_INSERT_TABLE_B.setField("OP_STATUS", bqds.getField("OP_STATUS"));

		buds_INSERT_TABLE_B.setField("FLOW_NO", bqds.getField("FLOW_NO"));
	}

	/**
	 * 設定傳入新增備份檔（TABLE_C）之參數
	 * 
	 * @param DTAKK035Map
	 */
	private void setBuds_INSERT_TABLE_C_Fields() {

		buds_INSERT_TABLE_C.setField("EMP_ID", bqds.getField("EMP_ID"));

		buds_INSERT_TABLE_C.setField("DIV_NO", bqds.getField("DIV_NO"));

		buds_INSERT_TABLE_C.setField("EMP_NAME", bqds.getField("EMP_NAME"));

		buds_INSERT_TABLE_C.setField("BIRTHDAY", bqds.getField("BIRTHDAY"));

		buds_INSERT_TABLE_C.setField("POSITION", bqds.getField("POSITION"));

		buds_INSERT_TABLE_C.setField("UPDT_ID", bqds.getField("UPDT_ID"));

		buds_INSERT_TABLE_C.setField("UPDT_DATE", bqds.getField("UPDT_DATE"));

		buds_INSERT_TABLE_C.setField("OP_STATUS", bqds.getField("OP_STATUS"));

		buds_INSERT_TABLE_C.setField("FLOW_NO", bqds.getField("FLOW_NO"));
	}

	/**
	 * 執行批次並記錄輸出件數且處理錯誤件
	 * 
	 * @param action
	 * @param buds
	 * @param sql
	 * @param tableName
	 * @param executeStatusType
	 * @return
	 * @throws DBException
	 */
	private int executeBatchByBatchUpdateDataSet(String action,
			BatchUpdateDataSet buds, String key, String tableName,
			int executeStatusType) throws DBException {

		// 回傳執行的結果 , 可參考最下面的代碼表
		int buds_Ret[] = buds.executeBatch();

		// 重設錯誤的陣列
		Object errObject[][] = errorHandler.getErrorArray(
				buds.getBatchUpdateErrorArray(), buds_Ret,
				buds.getBatchMapsArray(), executeStatusType);

		// executebatch錯誤處理
		// 回傳的物件 為 Object[i][3] ,
		// Object[i][0] 代表第幾筆錯誤 , index 由 0 開始 ,
		// Object[i][1] 為 Map , 表示錯誤的 key 及 value
		// Object[i][2] 為SQLException , 可由 SQLSTATE 及 CODE 判斷何種錯誤
		if (errObject != null && errObject.length > 0) {

			for (int i = 0; i < errObject.length; i++) {

				Map errorDataMap = (Map) errObject[i][1];

				sbf.append(action).append(tableName).append("異常");
				sbf.append("EMP_ID = ").append(errorDataMap.get("EMP_ID"));
				sbf.append("、DIV_NO = ").append(errorDataMap.get("DIV_NO"));

				String message = sbf.toString();
				sbf.delete(0, sbf.length());

				errorLog.addErrorLog(message, errObject[i][2]);

			}
		}

		// 取出addBatch內的件數
		int outputCount = buds_Ret.length;

		// 將輸出件數扣除掉Insert時發生的錯誤
		outputCount -= errObject.length;

		groupHandler.removeIndex(errObject, key);

		return outputCount;

	}

	/**
	 * 
	 * @param buds
	 * @param key
	 * @return
	 * @throws DBException
	 */
	private int reDoBatchByBatchUpdateDataSet(BatchUpdateDataSet buds,
			String key) throws DBException {

		// 取得正確的資料
		List redoList = groupHandler.filterExecuteList(
				buds.getBatchMapsArray(), key);

		// 設定 redo 的參數
		batchProcesser.setFields(redoList, buds);

		// 重新執行
		int output[] = buds.executeBatch();

		return output.length;

	}
	
	/**
     * EIE串聯錯誤訊息
     * @param eie
     * @param errMsg     * @return
     */
    private ErrorInputException formatErrMsg(ErrorInputException eie, String errMsg) {
        if (eie == null) {
            eie = new ErrorInputException();
        }
        eie.appendMessage(errMsg);

        return eie;
    }

}
/*
 * ------------------------------------------------------------------------------
 * --------------------- | 錯誤原因 | 回傳碼 | 說明 |
 * ------------------------------------
 * --------------------------------------------------------------- | 資料類型不相容 |
 * -3 | 數字或日期格式有誤 |
 * --------------------------------------------------------------
 * ------------------------------------- | 資料重覆 | -3 | 可由SQLException 之
 * ErrorCode 判斷 , ( -803 ) |
 * ----------------------------------------------------
 * ----------------------------------------------- | | | DB 中欄位長度為 2 , 若傳入 3
 * 以上會發生嚴重錯誤 | | 數字長度過長 | -3 | 無法正確判斷哪一筆異常 , 回傳的 int[] 全部給 -3 | | | |
 * 錯誤訊息都給相同的SQLException |
 * ------------------------------------------------------
 * --------------------------------------------- | 修改或刪除不到 | 0 | 自行由 int[]
 * 中的代碼逐筆判斷 |
 * --------------------------------------------------------------------
 * ------------------------------- | 成功 | 1 or 1 以上 | 異動的件數 |
 * --------------------
 * ----------------------------------------------------------
 * ---------------------
 */