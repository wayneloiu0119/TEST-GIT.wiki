package com.cathay.xx.zx.module;

import java.util.List;
import java.util.Map;

import org.apache.commons.collections.MapUtils;
import org.apache.commons.lang.StringUtils;

import com.cathay.common.exception.ErrorInputException;
import com.cathay.common.exception.ModuleException;
import com.cathay.common.im.util.VOTool;
import com.cathay.common.service.authenticate.UserObject;
import com.cathay.common.util.DATE;
import com.cathay.common.util.db.DBUtil;
import com.cathay.rz.n0.module.RZ_N0Z001;
import com.cathay.util.Transaction;
import com.cathay.xx.vo.DTXXTP01;

import com.igsapp.db.DataSet;
import com.igsapp.wibc.dataobj.Context.ResponseContext;

/*
 * <pre>
 * DATE Version Description Author
 * 2012/11/22  1.0 Create  張○翔
 * 一、  程式功能概要說明：
 * 模組名稱    員工基本資料查詢模組
 * 模組ID    XX_ZX0100
 * 概要說明    員工基本資料查詢模組
 * 二、使用檔案：
 * 項次  中文說明    程式名稱
 * 1.      無   
 * 三、  使用模組：
 * 項次  中文說明    檔案名稱
 * 1.      員工基本資料檔 DTXXTP01
 * @author 吳誌倫
 * @since 20200702
 * </pre>
 * 
 */
@SuppressWarnings("rawtypes")
//rawtypes unchecked
public class XX_ZX0100 {

    private static final String SQL_query_001 = "com.cathay.xx.zx.module.XX_ZX0100.SQL_query_001";

    private static final String SQL_insert_001 = "com.cathay.xx.zx.module.XX_ZX0100.SQL_insert_001";

    private static final String SQL_update_001 = "com.cathay.xx.zx.module.XX_ZX0100.SQL_update_001";

    private static final String SQL_delete_001 = "com.cathay.xx.zx.module.XX_ZX0100.SQL_delete_001";

    /**
     * 查詢員工基本資料
     * @param reqMap 
     * @return 員工基本資料檔
     * @throws ModuleException 
     */

    public List<Map> query(Map reqMap) throws ModuleException {
        // 根據 reqMap 的員工編號與單位代號為查詢條件 
        // 若查詢條件資料為空，不當作查詢條件，若單位代號有值，使用LIKE 模糊查詢

        String EMP_ID = MapUtils.getString(reqMap, "EMP_ID");
        String DIV_NO = MapUtils.getString(reqMap, "DIV_NO");

        DataSet ds = Transaction.getDataSet();
        if (StringUtils.isNotEmpty(EMP_ID)) {
            ds.setField("EMP_ID", EMP_ID);
        }

        if (StringUtils.isNotEmpty(DIV_NO)) {
            StringBuilder sb = new StringBuilder();
            ds.setField("DIV_NO", sb.append('%').append(DIV_NO).append('%').toString());
        }

        List<Map> rtnList = VOTool.findToMaps(ds, SQL_query_001);

        // 取得審批狀態中文
        new RZ_N0Z001().putOP_STATUS_NM(rtnList, "XXZX0101");

        return rtnList;
    }

    /**
     * 退回
     * @param vo 員工檔
     * @throws ModuleException
     */
    public void reject(DTXXTP01 vo) throws ModuleException {
        // 針對傳入參數進行檢核
        if (vo == null) {
            throw new ErrorInputException("員工檔不可為空");
        }

        if (StringUtils.isBlank(vo.getEMP_ID())) {
            throw new ErrorInputException("人員ID不可為空");
        }
        // 更新狀態 至輸入件10
        vo.setOP_STATUS(10);
        VOTool.update(vo);
    }

    /**
     * 新增人員基本資料
     * @param reqMap
     * @param user
     * @throws ModuleException
     */
    public void insert(Map reqMap, UserObject user) throws ModuleException {

        // 針對傳入參數進行檢核
        ErrorInputException eie = null;
        if (reqMap == null || reqMap.isEmpty()) {
            eie = getEie(eie, "傳入參數不可為空");
        }
        if (user == null) {
            eie = getEie(eie, "使用者資訊不可為空");
        }
        if (eie != null) {
            throw eie;
        }

        String EMP_ID = MapUtils.getString(reqMap, "EMP_ID");
        if (StringUtils.isBlank(EMP_ID)) {
            eie = getEie(eie, "人員ID不可為空");
        }
        String BIRTHDAY = MapUtils.getString(reqMap, "BIRTHDAY");
        if (StringUtils.isNotBlank(BIRTHDAY) && !DATE.isDate(BIRTHDAY)) {
            eie = getEie(eie, "生日日期格式有誤");
        } else if (StringUtils.isBlank(BIRTHDAY)) {
            BIRTHDAY = null;
        }
        if (eie != null) {
            throw eie;
        }
        String USER_ID = user.getEmpID();
        String FLOW_NO = new RZ_N0Z001().startFlow("XXZX0101", "新增", "", USER_ID, user.getDivNo());

        DataSet ds = Transaction.getDataSet();

        ds.setField("EMP_ID", EMP_ID);
        ds.setField("DIV_NO", reqMap.get("DIV_NO"));
        ds.setField("EMP_NAME", reqMap.get("EMP_NAME"));
        ds.setField("BIRTHDAY", BIRTHDAY);
        ds.setField("POSITION", reqMap.get("POSITION"));
        ds.setField("UPDT_ID", USER_ID);
        ds.setField("UPDT_DATE", DATE.currentTime());
        ds.setField("OP_STATUS", 10);
        ds.setField("FLOW_NO", FLOW_NO);

        // 將資料新增至 員工基本資料檔 DBXX.DTXXTP01
        DBUtil.executeUpdate(ds, SQL_insert_001);

    }

    /**
     * 修改人員基本資料
     * @param reqMap
     * @param user
     * @throws ModuleException
     */
    public void update(Map reqMap, UserObject user) throws ModuleException {

        // 針對傳入參數進行檢核
        ErrorInputException eie = null;
        if (reqMap == null || reqMap.isEmpty()) {
            eie = getEie(eie, "傳入參數不可為空");
        }
        if (user == null) {
            eie = getEie(eie, "使用者資訊不可為空");
        }
        if (eie != null) {
            throw eie;
        }
        
        String EMP_ID = MapUtils.getString(reqMap, "EMP_ID");
        if (StringUtils.isBlank(EMP_ID)) {
            eie = getEie(eie, "人員ID不可為空");
        }
        String BIRTHDAY = MapUtils.getString(reqMap, "BIRTHDAY");
        if (StringUtils.isNotBlank(BIRTHDAY) && !DATE.isDate(BIRTHDAY)) {
            eie = getEie(eie, "生日日期格式有誤");
        } else if (StringUtils.isBlank(BIRTHDAY)) {
            BIRTHDAY = null;
        }
        if (eie != null) {
            throw eie;
        }
        String USER_ID = user.getEmpID();
    
        DataSet ds = Transaction.getDataSet();

        ds.setField("EMP_ID", EMP_ID);
        ds.setField("DIV_NO", reqMap.get("DIV_NO"));
        ds.setField("EMP_NAME", reqMap.get("EMP_NAME"));
        ds.setField("BIRTHDAY", BIRTHDAY);
        ds.setField("POSITION", reqMap.get("POSITION"));
        ds.setField("UPDT_ID", USER_ID);
        ds.setField("UPDT_DATE", DATE.currentTime());
        ds.setField("OP_STATUS", 10);
        //ds.setField("FLOW_NO", FLOW_NO);

        // 修改員工基本資料檔 DBXX.DTXXTP01
        DBUtil.executeUpdate(ds, SQL_update_001);

    }

    /**
     * 刪除人員基本資料
     * @param reqMap
     * @throws ModuleException
     */
    public void delete(Map reqMap) throws ModuleException {
        
     // 針對傳入參數進行檢核
        ErrorInputException eie = null;
        if (reqMap == null || reqMap.isEmpty()) {
            eie = getEie(eie, "傳入參數不可為空");
        }
        if (eie != null) {
            throw eie;
        }
        
        String EMP_ID = MapUtils.getString(reqMap, "EMP_ID");
        if (StringUtils.isBlank(EMP_ID)) {
            eie = getEie(eie, "人員ID不可為空");
        }
        if (eie != null) {
            throw eie;
        }
        
        DataSet ds = Transaction.getDataSet();

        ds.setField("EMP_ID", EMP_ID);

        // 刪除員工基本資料檔 DBXX.DTXXTP01
        DBUtil.executeUpdate(ds, SQL_delete_001);
    }
    
    /**
     * 取得EIE實體
     * @param eie
     * @param ErrorMsg
     * @return
     */
    private ErrorInputException getEie(ErrorInputException eie, String ErrorMsg) {
        if (eie == null) {
            eie = new ErrorInputException();
        }
        eie.appendMessage(ErrorMsg);
        return eie;
    }

}
