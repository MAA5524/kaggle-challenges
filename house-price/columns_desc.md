
### هدف (Target)
| ستون | توضیح |
|------|-------|
| **SalePrice** | قیمت فروش ملک (به دلار) – **متغیر هدف** که باید پیش‌بینی کنی. |

---

## 1. اطلاعات کلی ملک (General Property Info)

| ستون | توضیح |
|------|-------|
| **MSSubClass** | نوع ساختمان (کد عددی): <br>20: یک طبقه جدید (بعد 1946)<br>30: یک طبقه قدیمی (قبل 1945)<br>60: دو طبقه جدید<br>70: دو طبقه قدیمی<br>120: PUD یک طبقه جدید<br>و... (لیست کامل در بالا) |
| **MSZoning** | طبقه‌بندی منطقه‌ای: RL (مسکونی کم تراکم)، RM (متوسط)، C (تجاری)، FV (روستایی شناور)، ... |
| **LotFrontage** | طول خط خیابان متصل به ملک (به فوت) – **ممکنه NaN باشه** |
| **LotArea** | مساحت زمین (به فوت مربع) |
| **Street** | نوع دسترسی جاده: Pave (آسفالت)، Grvl (شن) |
| **Alley** | نوع کوچه پشتی: Pave، Grvl، **NA = بدون کوچه** |
| **LotShape** | شکل زمین: Reg (منظم)، IR1 (نامنظم کم)، IR2، IR3 |
| **LandContour** | صافی زمین: Lvl (تخت)، Bnk (شیب تند از خیابان)، HLS (تپه‌ای)، Low (گود) |
| **Utilities** | امکانات: AllPub (همه عمومی)، NoSeWa (بدون فاضلاب)، ELO (فقط برق) |
| **LotConfig** | موقعیت زمین: Inside، Corner، CulDSac (بن‌بست)، FR2 (دو جبهه)، ... |
| **LandSlope** | شیب زمین: Gtl (ملایم)، Mod (متوسط)، Sev (شدید) |
| **Neighborhood** | نام محله در شهر Ames (مثل Northridge، OldTown، Somerset و...) |
| **Condition1** | نزدیکی به شرایط خاص: Norm (عادی)، Artery (خیابان اصلی)، PosN (پارک)، Feedr، Railroad و... |
| **Condition2** | همان Condition1 اما اگر دو تا شرط باشه (معمولاً Norm) |

---

## 2. نوع و سبک ساختمان (Building Type & Style)

| ستون | توضیح |
|------|-------|
| **BldgType** | نوع سکونت: 1Fam (تک خانواری)، 2fmCon (تبدیل شده)، TwnhsE (تاون‌هاوس انتهایی)، Duplx، ... |
| **HouseStyle** | سبک خانه: 1Story، 2Story، 1.5Fin (نیمه دوم تکمیل)، SLvl (Split Level)، SFoyer و... |
| **OverallQual** | کیفیت کلی مصالح و پایان کار (1-10): 10=عالی، 5=متوسط |
| **OverallCond** | وضعیت کلی خانه (1-10): مشابه بالا |
| **YearBuilt** | سال ساخت اولیه |
| **YearRemodAdd** | سال بازسازی (اگر بازسازی نشده = YearBuilt) |

---

## 3. سقف و نمای خارجی (Roof & Exterior)

| ستون | توضیح |
|------|-------|
| **RoofStyle** | نوع سقف: Gable (دو شیب)، Hip، Flat، Gambrel، Mansard، Shed |
| **RoofMatl** | جنس سقف: CompShg (کامپوزیت استاندارد)، Tar&Grv، Wood Shingles، ... |
| **Exterior1st** | جنس نمای اصلی: VinylSd، MetalSd، HdBoard، Wd Sdng، ... |
| **Exterior2nd** | جنس نمای دوم (اگر دو تا باشه) – ممکنه **همان Exterior1st** باشه |
| **MasVnrType** | نوع روکش آجری: BrkFace، Stone، **None**، BrkCmn |
| **MasVnrArea** | مساحت روکش آجری (فوت مربع) – **اگر None باشه = 0** |
| **ExterQual** | کیفیت نمای خارجی: Ex, Gd, TA, Fa, Po |
| **ExterCond** | وضعیت فعلی نمای خارجی: Ex, Gd, TA, Fa, Po |

---

## 4. زیرزمین (Basement)

| ستون | توضیح |
|------|-------|
| **Foundation** | نوع فونداسیون: PConc (بتن ریخته)، CBlock، BrkTil، Slab، ... |
| **BsmtQual** | ارتفاع زیرزمین: Ex (≥100 اینچ)، Gd (90-99)، TA (80-89)، **NA = بدون زیرزمین** |
| **BsmtCond** | وضعیت زیرزمین: Ex, Gd, TA, Fa, Po, **NA** |
| **BsmtExposure** | نورگیری/دسترسی: Gd (خروجی باغچه)، Av، Mn، **No**، **NA** |
| **BsmtFinType1** | کیفیت تکمیل نوع 1: GLQ (عالی)، ALQ، BLQ، Rec، LwQ، Unf، **NA** |
| **BsmtFinSF1** | مساحت تکمیل شده نوع 1 (فوت مربع) |
| **BsmtFinType2** | کیفیت تکمیل نوع 2 (اگر چند نوع باشه) – معمولاً **Unf** یا **NA** |
| **BsmtFinSF2** | مساحت تکمیل شده نوع 2 |
| **BsmtUnfSF** | مساحت تکمیل نشده زیرزمین |
| **TotalBsmtSF** | کل مساحت زیرزمین (تکمیل + تکمیل نشده) |

---

## 5. گرمایش، برق، تهویه (Heating & Utilities)

| ستون | توضیح |
|------|-------|
| **Heating** | نوع گرمایش: GasA (گاز اجباری)، Grav، Floor، Wall، ... |
| **HeatingQC** | کیفیت گرمایش: Ex, Gd, TA, Fa, Po |
| **CentralAir** | کولر مرکزی: Y/N |
| **Electrical** | سیستم برق: SBrkr (استاندارد)، FuseA، FuseF، Mix |

---

## 6. مساحت طبقات (Area & Rooms)

| ستون | توضیح |
|------|-------|
| **1stFlrSF** | مساحت طبقه اول |
| **2ndFlrSF** | مساحت طبقه دوم (0 اگر یک طبقه باشه) |
| **LowQualFinSF** | مساحت تکمیل ضعیف (همه طبقات) – معمولاً 0 |
| **GrLivArea** | مساحت زندگی بالای زمین (1st + 2nd + ...) – **خیلی مهمه** |
| **BsmtFullBath** | حمام کامل در زیرزمین |
| **BsmtHalfBath** | نیم‌حمام در زیرزمین |
| **FullBath** | حمام کامل بالای زمین |
| **HalfBath** | نیم‌حمام بالای زمین |
| **BedroomAbvGrd** | تعداد اتاق خواب بالای زمین (بدون زیرزمین) |
| **KitchenAbvGrd** | تعداد آشپزخانه بالای زمین (معمولاً 1) |
| **KitchenQual** | کیفیت آشپزخانه: Ex, Gd, TA, Fa, Po |
| **TotRmsAbvGrd** | کل اتاق‌های بالای زمین (**بدون حمام**) |
| **Functional** | عملکرد خانه: Typ (عادی)، Min1/Min2، Maj1، Sev، ... |
| **Fireplaces** | تعداد شومینه |
| **FireplaceQu** | کیفیت شومینه: Ex, Gd, TA, Fa, Po, **NA = بدون شومینه** |

---

## 7. گاراژ (Garage)

| ستون | توضیح |
|------|-------|
| **GarageType** | موقعیت گاراژ: Attchd، Detchd، BuiltIn، Basment، **NA = بدون گاراژ** |
| **GarageYrBlt** | سال ساخت گاراژ (ممکنه NaN باشه) |
| **GarageFinish** | تکمیل داخلی: Fin، RFn، Unf، **NA** |
| **GarageCars** | ظرفیت گاراژ (تعداد ماشین) – **عدد صحیح** |
| **GarageArea** | مساحت گاراژ (فوت مربع) |
| **GarageQual** | کیفیت گاراژ: Ex, Gd, TA, Fa, Po, **NA** |
| **GarageCond** | وضعیت گاراژ: Ex, Gd, TA, Fa, Po, **NA** |
| **PavedDrive** | جاده ورودی گاراژ: Y (آسفالت)، P (نیمه)، N (خاک/شن) |

---

## 8. فضاهای خارجی (Outdoor Areas)

| ستون | توضیح |
|------|-------|
| **WoodDeckSF** | مساحت دک چوبی |
| **OpenPorchSF** | مساحت ایوان باز |
| **EnclosedPorch** | مساحت ایوان بسته |
| **3SsnPorch** | مساحت ایوان سه‌فصل |
| **ScreenPorch** | مساحت ایوان با توری |
| **PoolArea** | مساحت استخر (معمولاً 0) |
| **PoolQC** | کیفیت استخر: Ex, Gd, TA, Fa, **NA = بدون استخر** |
| **Fence** | کیفیت حصار: GdPrv، MnPrv، GdWo، **NA = بدون حصار** |
| **MiscFeature** | ویژگی خاص: Shed، Gar2، Elev، TenC، **NA = هیچی** |
| **MiscVal** | ارزش مالی ویژگی خاص (معمولاً 0) |

---

## 9. فروش (Sale Info)

| ستون | توضیح |
|------|-------|
| **MoSold** | ماه فروش (1-12) |
| **YrSold** | سال فروش (2006-2010) |
| **SaleType** | نوع فروش: WD (عادی)، New (جدید)، COD، ... |
| **SaleCondition** | وضعیت فروش: Normal، Abnorml، Partial (جدید)، Family، ... |
