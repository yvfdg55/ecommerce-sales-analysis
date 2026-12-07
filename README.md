# تحليل بيانات متجر إلكتروني لتحسين استراتيجية المبيعات

تحليل استكشافي لبيانات مبيعات متجر إلكتروني خلال عام 2019 باستخدام Python وJupyter Notebook، بهدف استخراج مؤشرات تساعد على تحسين استراتيجية المبيعات.

## محتويات المشروع

- `Sales/`: ملفات المبيعات الشهرية من يناير إلى ديسمبر 2019.
- `Sales_analysis.ipynb`: دفتر Jupyter الذي يحتوي على خطوات التحميل والتنظيف والتحليل والتصور البياني.

## أهداف التحليل

يتضمن المشروع:

- دمج ملفات المبيعات الشهرية في إطار بيانات واحد.
- فحص أنواع البيانات والقيم المفقودة والتكرارات والقيم الفريدة.
- تنظيف الصفوف غير الصالحة وتحويل الكمية والسعر إلى أنواع رقمية.
- حساب قيمة المبيعات لكل طلب من خلال ضرب الكمية في سعر الوحدة.
- تحديد الأشهر الأعلى من حيث إجمالي المبيعات.
- تحليل المبيعات حسب المدينة والولاية.
- تحديد المنتجات الأكثر طلبًا من حيث الكمية.
- تحليل أوقات الطلب لاكتشاف الفترات الأكثر نشاطًا.
- استخدام مخططات الأعمدة لعرض النتائج بصريًا.

## المتطلبات

- Python 3.9 أو أحدث
- Jupyter Notebook أو JupyterLab
- pandas
- matplotlib
- seaborn

لتثبيت الحزم:

```bash
pip install pandas matplotlib seaborn jupyter
```

## التشغيل

1. افتح مجلد المشروع في Jupyter أو JupyterLab.
2. تأكد من وجود مجلد `Sales` في المسار نفسه الموجود فيه الدفتر.
3. افتح `Sales_analysis.ipynb`.
4. نفّذ الخلايا بالترتيب من البداية إلى النهاية.

يمكن تشغيل الدفتر مباشرة باستخدام:

```bash
jupyter notebook Sales_analysis.ipynb
```

## ملاحظات على البيانات

تحتوي البيانات على معلومات الطلبات والمنتجات والكميات والأسعار وتواريخ الطلب وعناوين الشراء. ينفذ الدفتر تنظيفًا للقيم المفقودة والصفوف المكررة والصفوف التي تحتوي على رؤوس أعمدة مكررة قبل إجراء الحسابات.

## English Summary

An exploratory analysis of e-commerce sales data for 2019 using Python and Jupyter Notebook. The project combines twelve monthly CSV files, cleans invalid and missing records, calculates order-level sales, and analyzes performance by month, city, product, and order time.

### Project files

- `Sales/` — monthly sales CSV files from January through December 2019.
- `Sales_analysis.ipynb` — the complete data cleaning, analysis, and visualization notebook.

### Run locally

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook Sales_analysis.ipynb
```

Keep the `Sales` folder in the same directory as the notebook so that all monthly CSV files can be loaded correctly.
