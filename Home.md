  /**
	 * method 6: 逐筆處理
	 * 
	 * @param
	 * @return
	 * @throws Exception
	 * 
	 */
	private void doProcess() throws Exception {

		doQuery();
		int count = 0;

		// 存出檔案：格式化日期
		Date date = new Date();
		SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
		String today = sdf.format(date);		
		// 存到新檔，依 SPEC 給檔名
		File file = new File(
				"D:\\practice_view\\XX_SRC\\XXWeb\\JavaSource\\com\\cathay\\xx\\tp\\bak\\人員檔備份_"
						+ today + ".txt");
		file.createNewFile();
		FileWriter fw = new FileWriter(file);
		fw.write("txt file starts : \r\n");

		if (getInputCount() > 0) {

			countManager.addCountNumber(INPUT_COUNT, getInputCount());
			// 3. 分批執行 & 逐筆處理資料。fetchData(bqds)表示全部共有幾批, goNext() 表示執行下一批
			try {
				// 3-1.
				buds = getBatchUpdateDataSet();
				buds.preparedBatch(SQL_INSERT_001);

				// 3-2. 分批取得，逐筆處理資料
				for (prepareFetch(); fetchData(bqds); goNext()) {

					log.fatal("=================== INSERT_START_TIME = "
							+ DATE.getDBTimeStamp());
					// 分批交易開始
					buds.beginTransaction();
					try {
						// 逐筆處理
						while (bqds.next()) {

							// 1. 取得資料
							Object EMP_ID = bqds.getField("EMP_ID");
							Object EMP_NAME = bqds.getField("EMP_NAME");
							Object DIV_NO = bqds.getField("DIV_NO");
							Object BIRTHDAY = bqds.getField("BIRTHDAY");
							Object POSITION = bqds.getField("POSITION");
							Object UPDT_ID = bqds.getField("UPDT_ID");
							Object UPDT_DATE = bqds.getField("UPDT_DATE");
							Object OP_STATUS = bqds.getField("OP_STATUS");
							Object FLOW_NO = bqds.getField("FLOW_NO");

							
							// BIRTHDAY 型別 java.sql.Date, 格式 yyyy-mm-dd
							// String s_birthday =
							// ObjectUtils.toString(bqds.getField("BIRTHDAY"));
							// SimpleDateFormat sdf = new
							// SimpleDateFormat("yyyy-MM-dd");
							// java.util.Date d_birthday =
							// sdf.parse(s_birthday);
							// java.sql.Date BIRTHDAY = new
							// java.sql.Date(d_birthday.getTime());
//							System.out.println("TYPE of BIRTHDAY : "
//									+ BIRTHDAY);

							// String POSITION =
							// ObjectUtils.toString(bqds.getField("POSITION"));
							// String UPDT_ID =
							// ObjectUtils.toString(bqds.getField("UPDT_ID"));

							// UPDT_DATE 型別 Timestamp (轉換 OK)
							// String updt_date =
							// ObjectUtils.toString(bqds.getField("UPDT_DATE"));
							// SimpleDateFormat sdf2 = new
							// SimpleDateFormat("yyyy-MM-dd hh:mm:ss.SSSSSS");
							// Date parseUpdtDate = sdf2.parse(updt_date);
							// Timestamp UPDT_DATE = new
							// java.sql.Timestamp(parseUpdtDate.getTime());
//							System.out.println("TYPE of UPDT_DATE : "
//									+ UPDT_DATE);

							// OP_STATUS 型別 Int
							// String opStatus =
							// ObjectUtils.toString(bqds.getField("OP_STATUS"));
							// int OP_STATUS = Integer.parseInt(opStatus);

							// String FLOW_NO =
							// ObjectUtils.toString(bqds.getField("FLOW_NO"));

							buds.setField("EMP_ID", EMP_ID);
							buds.setField("EMP_NAME", EMP_NAME);
							buds.setField("DIV_NO", DIV_NO);
							buds.setField("BIRTHDAY", BIRTHDAY);
							buds.setField("POSITION", POSITION);
							buds.setField("UPDT_ID", UPDT_ID);
							buds.setField("UPDT_DATE", UPDT_DATE);
							buds.setField("OP_STATUS", OP_STATUS);
							buds.setField("FLOW_NO", FLOW_NO);

							System.out
									.println("================ buds is here :  =====================");
							System.out.println("buds : " + buds);
							System.out.println("buds.getField(0, EMP_ID) : "
									+ buds.getField(0, EMP_ID));// buds第 0筆的
																// EMP_ID資料
																// console 會跑
																// java.lang.NullPointerException
							System.out
									.println("================ buds is end =====================");

							// 2. 整筆資料加入 DTXXTP01_BAK (Line 338 ~ 346 檢查有資料， OK)
							buds.addBatch();
							count += 1;
							System.out
									.println("Now we have " + count + " data");
							System.out
									.println("======================>>>>>>>>>>>>>>>");
							System.out
									.println("buds - buds.getDataSetDatas() : "
											+ buds.getDataSetDatas());
							System.out.println("buds - buds.getBatchCount() : "
									+ buds.getBatchCount());
							System.out
									.println("buds - buds.getBatchMapsArray() : "
											+ buds.getBatchMapsArray());
							System.out
									.println("======================>>>>>>>>>>>>>>>");
							// 可以拿出 buds 第 0 項的整個資料
							System.out
									.println("buds.getBatchMapsArray().get(0) : "
											+ buds.getBatchMapsArray().get(0));
							System.out
									.println("======================>>>>>>>>>>>>>>>");
						}

						// 逐筆處理完之後，批次執行(呼叫另一個方法)
						int[] result = executeBatchByBatchUpdateDataSet(buds);
						System.out
								.println("buds.getBatchCount() @executeBatchByBatchUpdateDataSet : "
										+ buds.getBatchCount());
						System.out
								.println(">>>>>>>>>>>>>>>>>>>>>>>>>>><<<<<<<<<<<<<<<<<<<<<<<<<<<<<<");
						System.out.println("Write batches into txt file.");
						fw.write("batch: " + count + "\r\n");
						for (int i = 0; i < buds.getBatchCount(); i++) {
							String oneLineInfo = buds.getBatchMapsArray()
									.get(i).toString();
							oneLineInfo = oneLineInfo.substring(1,
									oneLineInfo.length() - 1);
							fw.write("i = " + i + ": \t");
							fw.write(oneLineInfo);
							fw.write("\r\n");
						}

						// 分批交易結束
						buds.endTransaction();

						// 取出輸出件數
						int outputCount = result[0];
						int errorCount = result[1];
						countManager.addCountNumber(OUTPUT_COUNT, outputCount);
						System.out
								.println("======================>>>>>>>>>>>>>>>");
						System.out.println("outputCount = result[0] : "
								+ outputCount);
						System.out.println("errorCount = result[1] : "
								+ errorCount);

					} catch (Exception e) {
						// 4. 錯誤處理
						// 若分批執行過成中，發生異常 => 回復整批的作業
						buds.rollbackTransaction();
						// 設定回傳的訊息
						// memo 要顯示 "人員 ID：EMP_ID"
						String memo = "資料備份失敗";
						String EMP_ID = ObjectUtils.toString(bqds
								.getField("EMP_ID"));
						String errEMP_ID = "人員 ID: " + EMP_ID;
						log.fatal(memo, e);
						setExitCode(ERROR);
						// errorLog.addErrorLog(memo, e);
						errorLog.addErrorLog(memo, errEMP_ID);
						// 終止程式
						throw e;

					} finally {
						// 5. 最後要執行的步驟
						// 寫出錯誤件數記錄，每一批執行一次
						int errorCount = errorLog
								.getErrorCountAndWriteErrorMessage();
						// 記錄錯誤件數
						countManager.addCountNumber(ERROR_COUNT, errorCount);
						System.out
								.println("countManager.getCountNumber(ERROR_COUNT) : "
										+ countManager
												.getCountNumber(ERROR_COUNT));
					}

					log.fatal("=================== INSERT_END_TIME = "
							+ DATE.getDBTimeStamp());

				}// for loop end

			} catch (DBException dbe) {
				errorLog.addErrorLog("逐筆處理發生異常", dbe);
				throw new ModuleException("逐筆處理發生異常", dbe);
			} finally {
				System.out.println("prepare to close the txt file.");
				System.out
						.println(">>>>>>>>>>>>>>>>>>>>>>>>>>><<<<<<<<<<<<<<<<<<<<<<<<<<<<<<");
				fw.flush();
				fw.close();
				System.out.println("fw.flush()");
				System.out.println("fw.close()");
				System.out
						.println(">>>>>>>>>>>>>>>>>>>>>>>>>>><<<<<<<<<<<<<<<<<<<<<<<<<<<<<<");
			}

		}
	}