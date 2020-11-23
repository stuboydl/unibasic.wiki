`program GET.DICTS`
`$Copyright 2020 Codemaster Systems`
`* process to find changes in dictionaries to update source control (git)`

   `deffun cmrUtil(z) calling '*ws.defn*cmrUtilities'`
   `equ eGennoId to 'cm=POS.ID=GENNO.PACK'`
   `thisAcnt = downcase(@who)`

   `if thisAcnt # 'cm' then stop`
   `get(arg.) isLive else isLive = @false`

   `gosub OpenFiles`
   `crt @(-1):'- Checking dictionaries and VOC for changes, mode:':if isLive then '**LIVE**' else 'Check only'`
   `crt '-----------------------------------------'`
   `prtRow = 0`
   `recCnt = 0`
   `totCnt = 0`
   `upList = ''`

   `gosub CheckOrphans:`
   `gosub CheckChanges:`
   `gosub CheckVocChanges:`
   `gosub CheckGennos:`
   `gosub UpdateVersionStamp:`
   `writelist upList ON '$UPLIST'`
   `crt 'changes saved in &SAVEDLISTS&,$UPLIST'`
`stop`

`OpenFiles:`
   `open 'ARCONTROL'     to arcontrol   else stop`
   `open 'COMPANY'       to company     else stop`
   `open 'POS.ID'        to posId       else stop`
   `open 'SOURCE.DICTS'  to sourceDicts else stop`
   `open 'SOURCE.VOC'    to sourceVoc   else stop`
   `open 'VOC'           to voc         else stop`
`return`

`CheckOrphans:`
   `lstFnm  = ''`
   `prtRow += 2`
   `crt @(0,prtRow):'- Checking orphans for removal from ':thisAcnt`
   `prtRow += 2`
   `exec 'SSELECT SOURCE.DICTS IF ACCOUNT = ':quote(thisAcnt) capturing cap`
   `loop while readnext @id do`
      `if @id = eGennoId then continue`
      `recordId = if @id[1] = '$' then cmrUtil('getUVSafeName') else @id`
      `fileName = recordId['=',2,1]`
      `fileId   = recordId['=',3,9]`
      `if fileName # lstFnm then`
         `open 'dict',fileName to dictFile then lstFnm = fileName else dictFile = ''`
      `end`
      `if fileinfo(dictFile,0) then`
         `readv z from dictFile,fileId,0 else`
            `recCnt += 1`
            `crt @(0,prtRow):@(-4):recCnt,fileName:`
            `crt @(0,prtRow+1):@(-4):recCnt,fileId:`
            `upList<-1> = 'dif=>':@id:',':fileId`
            `if isLive then delete sourceDicts,@id`
         `end`
      `end else`
         `crt @(0,prtRow):@(-4):recCnt,fileName:`
         `crt @(0,prtRow+1):@(-4):recCnt,fileId:`
         `upList<-1> = 'din=>':@id:',':fileId`
         `if isLive then delete sourceDicts,@id`
      `end`
   `repeat`
   `if recCnt then prtRow += 2`
   `totCnt += recCnt`
   `crt @(0,prtRow):recCnt:' orphan records removed'`
`return`

`CheckChanges:`
   `prtRow += 2`
   `crt @(0,prtRow):'- Checking changes for add/update'`
   `prtRow += 2`
   `recCnt  = 0`
   `exec 'SSELECT VOC IF F1 LIKE "F..." AND F3 LIKE "...CM.DEFN...""...WS.DEFN...""...JC.DEFN...""D_...CONTROL..." AND @ID UNLIKE "&..." AND @ID UNLIKE "QF..." AND @ID UNLIKE "QREM..." AND @ID UNLIKE "....INDEX"' rtnlist listA capturing cap`
   `loop while readnext fileName from listA do`
`if fileName = 'DMGC' then debug`
      `open 'dict',fileName to dictFile then`
         `crt @(0,prtRow):@(-4):' checking ':fileName:`
         `gosub CheckDictChanges:`
      `end`
   `repeat`
   `totCnt += recCnt`
   `crt @(0,prtRow):recCnt:' records updated':`
`return`

`CheckDictChanges:`
   `select dictFile to listB`
   `loop while readnext dictId from listB do`
      `begin case`
      `case fileName[7] = 'CONTROL' and dictId[1,1] = '$' ;* ignr`
      `case dictId match '0X"FP"1N':@vm:'0X"FP"1N".GUI"':@vm:'0X"FP"1N".TXT"':@vm:'0X"FP"1N".XUI"':@vm:'0X"FP"1N".XAML"':@vm:'"$DUMMY"0X' ;* ignr`
      `case dictId = '@EMPTY.NULL' ;* ignr`
      `case @true`
         `read dr from dictFile,dictId then`
            `@id   = thisAcnt:'=':fileName:'=':dictId`
            `sourceId = cmrUtil('getWinSafeName')`
            `read tdr from sourceDicts,sourceId else tdr = '!!-!!'`
            `if dr<1,1>[' ',1,1]  = 'I' then dr  = dr[@am,1,9]`
            `* if tdr<1,1>[' ',1,1] = 'I' then tdr = tdr[@am,1,9]`
            `if tdr # dr then`
               `recCnt += 1`
               `crt @(0,prtRow+1):@(-4):recCnt,sourceId:`
               `crt recCnt,sourceId`
               `if tdr = '!!-!!' then upList<-1> = 'new=>':sourceId:',':dictId else upList<-1> = 'upd=>':sourceId:',':dictId`
               `if isLive then write dr on sourceDicts,sourceId`
            `end`
         `end`
      `end case`
   `repeat`
   `* crt @(0,prtRow+2):recCnt:' records updated'`
`return`

`CheckVocChanges:`
   `prtRow += 2`
   `crt @(0,prtRow):'- Checking VOC for orphans':`
   `recCnt = 0`
   `exec 'SSELECT SOURCE.VOC IF ACCOUNT = "':thisAcnt:'"' capturing cap`
   `loop while readnext @id do`
      `recordId = cmrUtil('getUVSafeName')`
      `fileName = recordId['=',2,1]`
      `fileId   = recordId['=',3,9]`
      `readv z from voc,fileId,0 else`
         `recCnt += 1`
         `crt @(0,prtRow+1):@(-4):recCnt,fileId:`
         `upList<-1> = 'dvo=>':@id:',':fileId`
         `if isLive then delete sourceVoc,@id`
      `end`
   `repeat`
   `prtRow += 2`
   `totCnt += recCnt`
   `crt @(0,prtRow):recCnt:' orphans removed'`

   `prtRow += 2`
   `crt @(0,prtRow):'- Checking VOC for changes':`
   `recCnt = 0`
   `exec 'SELECT VOC IF @ID UNLIKE "SYSID1N0N" AND @ID UNLIKE "QF..." AND UNLIKE "QREM..." AND # "RELLEVEL"' capturing cap`
   `loop while readnext vid do`
      `read vocRec from voc,vid then`
         `@id = thisAcnt:'=VOC=':vid ;*cmrUtil('getWinSafeName')`
         `sourceId = cmrUtil('getWinSafeName')`
         `read srcRec from sourceVoc,sourceId else srcRec = '!!-!!'`
         `if vocRec # srcRec then`
            `recCnt += 1`
            `crt @(0,prtRow+1):@(-4):recCnt,@id:`
            `if srcRec = '!!-!!' then upList<-1> = 'voc=>':sourceId:',':vid`
            `if isLive then write vocRec on sourceVoc,sourceId`
         `end`
      `end`
   `repeat`
   `prtRow += 2`
   `totCnt += recCnt`
   `crt @(0,prtRow):recCnt:' records updated'`
`return`

`CheckGennos:`

   `read sourceRec from sourceDicts,eGennoId else sourceRec = ''`
   `newSourceRec = ''`

   `exec 'SSELECT POS.ID IF @ID LIKE "GENNO...."' capturing cap`
   `loop while readnext recordId do`
      `readv z from posId,recordId,1 then`
        `newSourceRec<-1> = recordId:@vm:z`
      `end`
   `repeat`
   `if newSourceRec # sourceRec then`
      `upList<-1> = eGennoId`
      `if isLive then write newSourceRec on sourceDicts,eGennoId`
   `end`
`return`

`UpdateVersionStamp:`
   `read versionRec from company,'VERSION' else versionRec = ''`
   `if totCnt then`
      `if versionRec<2> < date() then`
         `versionRec<2> = date()`
         `if isLive then write versionRec on company,'VERSION'`
         `open 'DMACCOUNTS' to fdmac then`
            `hkstmp = versionRec<1>:'.':versionRec<2>`
            `if isLive then writev hkstmp on arcontrol,'PARAMS',10`
            `hkstmp = 'CMR_':hkstmp`
            `if isLive then writev hkstmp on sourceDicts,thisAcnt:'=ARCONTROL=PARAMS',10`
            `select fdmac`
            `loop while readnext id do`
               `if upcase(id) # upcase(thisAcnt) then`
                  `read dmacRec from fdmac,id then`
                     `path = dmacRec<1>`
                     `openpath path:'\VOC' to fvoc then`
                        `read vRec from fvoc,'COMPANY' then`
                           `if vRec<3> = '..\CM.DEFN\D_COMPANY' then`
                              `openpath path:'\COMPANY' to fcom then`
                                 `read vRec from fcom,'VERSION' then`
                                    `if isLive then write versionRec on fcom,'VERSION'`
                                    `prtRow += 1`
                                    `crt @(0,prtRow):@(-4):'Updating version at ':path['\',dcount(path,'\'),1]`
                                 `end`
                                 `read vRec from fvoc,'ARCONTROL' then`
                                    `if vRec<2> = 'D_ARCONTROL' then`
                                       `openpath path:'\D_ARCONTROL' to fcom then`
                                          `read prec from fcom,'PARAMS' then`
                                             `prec<10> = hkstmp`
                                             `if isLive then write prec on fcom,'PARAMS'`
                                          `end`
                                       `end`
                                    `end`
                                 `end`
                              `end`
                           `end`
                        `end`
                     `end`
                  `end`
               `end`
            `repeat`
         `end`
      `end else`
         `hkstmp = 'CMR_':versionRec<1>:'.':versionRec<2>:'*'`
      `end`
      `prtRow += 2`
      `crt @(0,prtRow):'- Updating ':thisAcnt:' version stamp to:':hkstmp`
   `end else`
      `crt @(0,prtRow):'- No changes found. Version not updated. ':'CMR_':versionRec<1>:'.':versionRec<2>:'*'`
   `end`
`return`
`end`
