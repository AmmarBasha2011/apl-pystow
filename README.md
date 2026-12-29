Last updated: 2026-12-04

# مكتبة pystow للغة APL

مكتبة pystow للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pystow`.

## التثبيت

```
عمار مكتبة تحميل pystow
```

أو من داخل مشروعك:

```apl
استورد pystow
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pystow`، فلازم تكون متسطبة:

```
pip install pystow
```

## الكلمات اللي بتضيفها

**281 عنصراً عربياً** (الدوال: 256، الثوابت: 25).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيستو_إعداد_ابي_إعداد_خطأ` | `pystow.config_api.ConfigError` | دالة |
| `بيستو_إعداد_ابي_اكتب_إعداد` | `pystow.config_api.write_config` | دالة |
| `بيستو_إعداد_ابي_جلب_إعداد` | `pystow.config_api.get_config` | دالة |
| `بيستو_إعداد_ابي_جلب_اسم` | `pystow.config_api.get_name` | دالة |
| `بيستو_إعداد_ابي_جلب_هوم` | `pystow.config_api.get_home` | دالة |
| `بيستو_ابي_اربط` | `pystow.api.join` | دالة |
| `بيستو_ابي_افتح` | `pystow.api.open` | دالة |
| `بيستو_ابي_افتح_جز` | `pystow.api.open_gz` | دالة |
| `بيستو_ابي_جلب_سينتينك_ترانسفورمير` | `pystow.api.get_sentence_transformer` | دالة |
| `بيستو_ابي_جوينباث_سقليت` | `pystow.api.joinpath_sqlite` | دالة |
| `بيستو_ابي_حمّل_بيكل` | `pystow.api.load_pickle` | دالة |
| `بيستو_ابي_حمّل_بيكل_جز` | `pystow.api.load_pickle_gz` | دالة |
| `بيستو_ابي_حمّل_جسون` | `pystow.api.load_json` | دالة |
| `بيستو_ابي_حمّل_دف` | `pystow.api.load_df` | دالة |
| `بيستو_ابي_حمّل_ردف` | `pystow.api.load_rdf` | دالة |
| `بيستو_ابي_حمّل_كسمل` | `pystow.api.load_xml` | دالة |
| `بيستو_ابي_حمّل_يامل` | `pystow.api.load_yaml` | دالة |
| `بيستو_ابي_فرّغ_بيكل` | `pystow.api.dump_pickle` | دالة |
| `بيستو_ابي_فرّغ_جسون` | `pystow.api.dump_json` | دالة |
| `بيستو_ابي_فرّغ_دف` | `pystow.api.dump_df` | دالة |
| `بيستو_ابي_فرّغ_ردف` | `pystow.api.dump_rdf` | دالة |
| `بيستو_ابي_فرّغ_كسمل` | `pystow.api.dump_xml` | دالة |
| `بيستو_ابي_مودول` | `pystow.api.module` | دالة |
| `بيستو_ابي_ينسور` | `pystow.api.ensure` | دالة |
| `بيستو_ابي_ينسور_اضمم_دف` | `pystow.api.ensure_zip_df` | دالة |
| `بيستو_ابي_ينسور_اضمم_نب` | `pystow.api.ensure_zip_np` | دالة |
| `بيستو_ابي_ينسور_افتح` | `pystow.api.ensure_open` | دالة |
| `بيستو_ابي_ينسور_افتح_اضمم` | `pystow.api.ensure_open_zip` | دالة |
| `بيستو_ابي_ينسور_افتح_بز_2` | `pystow.api.ensure_open_bz2` | دالة |
| `بيستو_ابي_ينسور_افتح_تارفيل` | `pystow.api.ensure_open_tarfile` | دالة |
| `بيستو_ابي_ينسور_افتح_جز` | `pystow.api.ensure_open_gz` | دالة |
| `بيستو_ابي_ينسور_افتح_زستد` | `pystow.api.ensure_open_zstd` | دالة |
| `بيستو_ابي_ينسور_افتح_سقليت` | `pystow.api.ensure_open_sqlite` | دالة |
| `بيستو_ابي_ينسور_افتح_سقليت_جز` | `pystow.api.ensure_open_sqlite_gz` | دالة |
| `بيستو_ابي_ينسور_افتح_لزما` | `pystow.api.ensure_open_lzma` | دالة |
| `بيستو_ابي_ينسور_بيكل` | `pystow.api.ensure_pickle` | دالة |
| `بيستو_ابي_ينسور_بيكل_جز` | `pystow.api.ensure_pickle_gz` | دالة |
| `بيستو_ابي_ينسور_تار_دف` | `pystow.api.ensure_tar_df` | دالة |
| `بيستو_ابي_ينسور_تار_كسمل` | `pystow.api.ensure_tar_xml` | دالة |
| `بيستو_ابي_ينسور_جسون` | `pystow.api.ensure_json` | دالة |
| `بيستو_ابي_ينسور_جسون_بز_2` | `pystow.api.ensure_json_bz2` | دالة |
| `بيستو_ابي_ينسور_جونزيب` | `pystow.api.ensure_gunzip` | دالة |
| `بيستو_ابي_ينسور_ردف` | `pystow.api.ensure_rdf` | دالة |
| `بيستو_ابي_ينسور_ساوب` | `pystow.api.ensure_soup` | دالة |
| `بيستو_ابي_ينسور_فروم_جوجل` | `pystow.api.ensure_from_google` | دالة |
| `بيستو_ابي_ينسور_فروم_س_3` | `pystow.api.ensure_from_s3` | دالة |
| `بيستو_ابي_ينسور_كسف` | `pystow.api.ensure_csv` | دالة |
| `بيستو_ابي_ينسور_كسمل` | `pystow.api.ensure_xml` | دالة |
| `بيستو_ابي_ينسور_كوستوم` | `pystow.api.ensure_custom` | دالة |
| `بيستو_ابي_ينسور_ونتار` | `pystow.api.ensure_untar` | دالة |
| `بيستو_ابي_ينسور_يامل` | `pystow.api.ensure_yaml` | دالة |
| `بيستو_ابي_ينسور_يكسيل` | `pystow.api.ensure_excel` | دالة |
| `بيستو_جراف_بويلد_جراف_ذاكرة_مؤقتة` | `pystow.graph.build_graph_cache` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة` | `pystow.graph.GraphCache` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة_اوت_يدجيس` | `pystow.graph.GraphCache.out_edges` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة_باثس` | `pystow.graph.GraphCachePaths` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة_باثس_فروم_ديريكتوري` | `pystow.graph.GraphCachePaths.from_directory` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة_باثس_يكسيستس` | `pystow.graph.GraphCachePaths.exists` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة_فروم_ديريكتوري` | `pystow.graph.GraphCache.from_directory` | دالة |
| `بيستو_جراف_جراف_ذاكرة_مؤقتة_ين_يدجيس` | `pystow.graph.GraphCache.in_edges` | دالة |
| `بيستو_جراف_سينجل_جراف_ذاكرة_مؤقتة` | `pystow.graph.SingleGraphCache` | دالة |
| `بيستو_جراف_سينجل_جراف_ذاكرة_مؤقتة_يدجيس` | `pystow.graph.SingleGraphCache.edges` | دالة |
| `بيستو_جيت_إنشاء_برانتش` | `pystow.git.create_branch` | دالة |
| `بيستو_جيت_بوش` | `pystow.git.push` | دالة |
| `بيستو_جيت_جلب_كورينت_برانتش` | `pystow.git.get_current_branch` | دالة |
| `بيستو_جيت_جلب_كورينت_كوميت_هاش` | `pystow.git.get_current_commit_hash` | دالة |
| `بيستو_جيت_جلب_كوميت_هاش_قبل` | `pystow.git.get_commit_hash_before` | دالة |
| `بيستو_جيت_جيت` | `pystow.git.git` | دالة |
| `بيستو_جيت_جيت_ستداوت` | `pystow.git.git_stdout` | دالة |
| `بيستو_جيت_شو` | `pystow.git.show` | دالة |
| `بيستو_جيت_فيتش` | `pystow.git.fetch` | دالة |
| `بيستو_جيت_كلون` | `pystow.git.clone` | دالة |
| `بيستو_جيت_كلون_تيمبدير` | `pystow.git.clone_tempdir` | دالة |
| `بيستو_جيت_كلون_جيثوب_تيمبدير` | `pystow.git.clone_github_tempdir` | دالة |
| `بيستو_جيت_كوميت` | `pystow.git.commit` | دالة |
| `بيستو_جيت_هل_ليكيلي_افتراضي_برانتش` | `pystow.git.is_likely_default_branch` | دالة |
| `بيستو_جيت_يملك_لوكال_برانتش` | `pystow.git.has_local_branch` | دالة |
| `بيستو_جيثوب_احذف_برانتش` | `pystow.github.delete_branch` | دالة |
| `بيستو_جيثوب_بوست_بول` | `pystow.github.post_pull` | دالة |
| `بيستو_جيثوب_جلب_افتراضي_برانتش` | `pystow.github.get_default_branch` | دالة |
| `بيستو_جيثوب_جلب_بول_ريكويستس` | `pystow.github.get_pull_requests` | دالة |
| `بيستو_جيثوب_جلب_توبيكس` | `pystow.github.get_topics` | دالة |
| `بيستو_جيثوب_جلب_توكين` | `pystow.github.get_token` | دالة |
| `بيستو_جيثوب_جلب_ريبوسيتوري` | `pystow.github.get_repository` | دالة |
| `بيستو_جيثوب_جلب_ريبوسيتوري_كوميت_اكتيفيتي` | `pystow.github.get_repository_commit_activity` | دالة |
| `بيستو_جيثوب_جلب_كونتريبوتيونس` | `pystow.github.get_contributions` | دالة |
| `بيستو_جيثوب_جلب_كونتينتس` | `pystow.github.get_contents` | دالة |
| `بيستو_جيثوب_جلب_هيديرس` | `pystow.github.get_headers` | دالة |
| `بيستو_جيثوب_جلب_وسير_يفينتس` | `pystow.github.get_user_events` | دالة |
| `بيستو_جيثوب_جلب_يسوي` | `pystow.github.get_issue` | دالة |
| `بيستو_جيثوب_جلب_يسويس` | `pystow.github.get_issues` | دالة |
| `بيستو_جيثوب_ريكويستس_احذف_جيثوب` | `pystow.github.requests_delete_github` | دالة |
| `بيستو_جيثوب_ريكويستس_بوست_جيثوب` | `pystow.github.requests_post_github` | دالة |
| `بيستو_جيثوب_ريكويستس_جلب_جيثوب` | `pystow.github.requests_get_github` | دالة |
| `بيستو_جيثوب_سيرتش_كود` | `pystow.github.search_code` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن` | `pystow.cache.Cached` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_JSON` | `pystow.cache.CachedJSON` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_JSON_حمّل` | `pystow.cache.CachedJSON.load` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_JSON_فرّغ` | `pystow.cache.CachedJSON.dump` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيانات_فرام` | `pystow.cache.CachedDataFrame` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيانات_فرام_حمّل` | `pystow.cache.CachedDataFrame.load` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيانات_فرام_فرّغ` | `pystow.cache.CachedDataFrame.dump` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيدانتيك` | `pystow.cache.CachedPydantic` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيدانتيك_حمّل` | `pystow.cache.CachedPydantic.load` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيدانتيك_فرّغ` | `pystow.cache.CachedPydantic.dump` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيكل` | `pystow.cache.CachedPickle` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيكل_حمّل` | `pystow.cache.CachedPickle.load` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_بيكل_فرّغ` | `pystow.cache.CachedPickle.dump` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_حمّل` | `pystow.cache.Cached.load` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_فرّغ` | `pystow.cache.Cached.dump` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_كوليكتيون` | `pystow.cache.CachedCollection` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_كوليكتيون_حمّل` | `pystow.cache.CachedCollection.load` | دالة |
| `بيستو_ذاكرة_مؤقتة_مخزّن_كوليكتيون_فرّغ` | `pystow.cache.CachedCollection.dump` | دالة |
| `بيستو_وتيلس_أساس_فروم_جزيب_اسم` | `pystow.utils.base_from_gzip_name` | دالة |
| `بيستو_وتيلس_ارتشيفيد_ملف_مكرر` | `pystow.utils.ArchivedFileIterator` | دالة |
| `بيستو_وتيلس_اسم_فروم_س_3_مفتاح` | `pystow.utils.name_from_s3_key` | دالة |
| `بيستو_وتيلس_اسم_فروم_ورل` | `pystow.utils.name_from_url` | دالة |
| `بيستو_وتيلس_افتح_ارتشيف` | `pystow.utils.open_archive` | دالة |
| `بيستو_وتيلس_افتح_اضمم_ريدير` | `pystow.utils.open_zip_reader` | دالة |
| `بيستو_وتيلس_افتح_اضمم_قاموس_ريدير` | `pystow.utils.open_zip_dict_reader` | دالة |
| `بيستو_وتيلس_افتح_اضمم_وريتير` | `pystow.utils.open_zip_writer` | دالة |
| `بيستو_وتيلس_افتح_تارفيل` | `pystow.utils.open_tarfile` | دالة |
| `بيستو_وتيلس_افتح_زيبفيل` | `pystow.utils.open_zipfile` | دالة |
| `بيستو_وتيلس_افتح_ينير_تارفيل` | `pystow.utils.open_inner_tarfile` | دالة |
| `بيستو_وتيلس_اقرأ_اضمم_نب` | `pystow.utils.read_zip_np` | دالة |
| `بيستو_وتيلس_اقرأ_تارفيل_كسف` | `pystow.utils.read_tarfile_csv` | دالة |
| `بيستو_وتيلس_اقرأ_تارفيل_كسمل` | `pystow.utils.read_tarfile_xml` | دالة |
| `بيستو_وتيلس_اقرأ_ردف` | `pystow.utils.read_rdf` | دالة |
| `بيستو_وتيلس_اقرأ_ردفليب` | `pystow.utils.read_rdflib` | دالة |
| `بيستو_وتيلس_اقرأ_زيبفيل_ردف` | `pystow.utils.read_zipfile_rdf` | دالة |
| `بيستو_وتيلس_اقرأ_زيبفيل_كسف` | `pystow.utils.read_zipfile_csv` | دالة |
| `بيستو_وتيلس_اقرأ_زيبفيل_كسمل` | `pystow.utils.read_zipfile_xml` | دالة |
| `بيستو_وتيلس_اقرأ_كسمل` | `pystow.utils.read_xml` | دالة |
| `بيستو_وتيلس_اقرأ_لزما_كسف` | `pystow.utils.read_lzma_csv` | دالة |
| `بيستو_وتيلس_اكتب_بيكل_جز` | `pystow.utils.write_pickle_gz` | دالة |
| `بيستو_وتيلس_اكتب_تارفيل_كسف` | `pystow.utils.write_tarfile_csv` | دالة |
| `بيستو_وتيلس_اكتب_تارفيل_كسمل` | `pystow.utils.write_tarfile_xml` | دالة |
| `بيستو_وتيلس_اكتب_ردفليب` | `pystow.utils.write_rdflib` | دالة |
| `بيستو_وتيلس_اكتب_زيبفيل_ردف` | `pystow.utils.write_zipfile_rdf` | دالة |
| `بيستو_وتيلس_اكتب_زيبفيل_كسف` | `pystow.utils.write_zipfile_csv` | دالة |
| `بيستو_وتيلس_اكتب_زيبفيل_كسمل` | `pystow.utils.write_zipfile_xml` | دالة |
| `بيستو_وتيلس_اكتب_زيبفيل_نب` | `pystow.utils.write_zipfile_np` | دالة |
| `بيستو_وتيلس_اكتب_سقل` | `pystow.utils.write_sql` | دالة |
| `بيستو_وتيلس_اكتب_لزما_كسف` | `pystow.utils.write_lzma_csv` | دالة |
| `بيستو_وتيلس_باتشيد_وريتير` | `pystow.utils.BatchedWriter` | دالة |
| `بيستو_وتيلس_باتشيد_وريتير_فلوش` | `pystow.utils.BatchedWriter.flush` | دالة |
| `بيستو_وتيلس_باتشيد_وريتير_وريتيرو` | `pystow.utils.BatchedWriter.writerow` | دالة |
| `بيستو_وتيلس_باتشيد_وريتير_وريتيروس` | `pystow.utils.BatchedWriter.writerows` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اقرأ_بيدانتيك_تسف` | `pystow.utils.pydantic_utils.read_pydantic_tsv` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اقرأ_بيدانتيك_جسون` | `pystow.utils.pydantic_utils.read_pydantic_json` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اقرأ_بيدانتيك_جسون_قائمة` | `pystow.utils.pydantic_utils.read_pydantic_json_list` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اقرأ_بيدانتيك_جسونل` | `pystow.utils.pydantic_utils.read_pydantic_jsonl` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اقرأ_بيدانتيك_يامل` | `pystow.utils.pydantic_utils.read_pydantic_yaml` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اكتب_بيدانتيك_جسون` | `pystow.utils.pydantic_utils.write_pydantic_json` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اكتب_بيدانتيك_جسون_قائمة` | `pystow.utils.pydantic_utils.write_pydantic_json_list` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اكتب_بيدانتيك_جسونل` | `pystow.utils.pydantic_utils.write_pydantic_jsonl` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_اكتب_بيدانتيك_يامل` | `pystow.utils.pydantic_utils.write_pydantic_yaml` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_تدفق_اكتب_بيدانتيك_جسونل` | `pystow.utils.pydantic_utils.stream_write_pydantic_jsonl` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_تكرار_بيدانتيك_تسف` | `pystow.utils.pydantic_utils.iter_pydantic_tsv` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_تكرار_بيدانتيك_جسونل` | `pystow.utils.pydantic_utils.iter_pydantic_jsonl` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_موديل_فرّغ_كوارجس` | `pystow.utils.pydantic_utils.ModelDumpKwargs` | دالة |
| `بيستو_وتيلس_بيدانتيك_وتيلس_موديل_فرّغ_يامل` | `pystow.utils.pydantic_utils.model_dump_yaml` | دالة |
| `بيستو_وتيلس_تارفيل_اكتب_بايتات` | `pystow.utils.tarfile_write_bytes` | دالة |
| `بيستو_وتيلس_تارفيل_وريتيستر` | `pystow.utils.tarfile_writestr` | دالة |
| `بيستو_وتيلس_تكرار_تاريد_فيليس` | `pystow.utils.iter_tarred_files` | دالة |
| `بيستو_وتيلس_تكرار_تاريد_كسفس` | `pystow.utils.iter_tarred_csvs` | دالة |
| `بيستو_وتيلس_تكرار_ريلد` | `pystow.utils.iter.reyield` | دالة |
| `بيستو_وتيلس_تكرار_زيبيد_فيليس` | `pystow.utils.iter_zipped_files` | دالة |
| `بيستو_وتيلس_تكرار_زيبيد_كسفس` | `pystow.utils.iter_zipped_csvs` | دالة |
| `بيستو_وتيلس_تكرار_سينتينيل` | `pystow.utils.iter.Sentinel` | دالة |
| `بيستو_وتيلس_جزيب_كومبريس` | `pystow.utils.gzip_compress` | دالة |
| `بيستو_وتيلس_جلب_دف_يو` | `pystow.utils.get_df_io` | دالة |
| `بيستو_وتيلس_جلب_ساوب` | `pystow.utils.get_soup` | دالة |
| `بيستو_وتيلس_جلب_كسمل_روت` | `pystow.utils.get_xml_root` | دالة |
| `بيستو_وتيلس_جلب_كوميت` | `pystow.utils.get_commit` | دالة |
| `بيستو_وتيلس_جلب_نب_يو` | `pystow.utils.get_np_io` | دالة |
| `بيستو_وتيلس_جونزيب` | `pystow.utils.gunzip` | دالة |
| `بيستو_وتيلس_ساف_افتح_ريدير` | `pystow.utils.safe_open_reader` | دالة |
| `بيستو_وتيلس_ساف_افتح_قاموس_وريتير` | `pystow.utils.safe_open_dict_writer` | دالة |
| `بيستو_وتيلس_ساف_افتح_وريتير` | `pystow.utils.safe_open_writer` | دالة |
| `بيستو_وتيلس_ساف_تارفيل_افتح` | `pystow.utils.safe_tarfile_open` | دالة |
| `بيستو_وتيلس_ساف_زيبفيل_افتح` | `pystow.utils.safe_zipfile_open` | دالة |
| `بيستو_وتيلس_مسار_إلى_سقليت` | `pystow.utils.path_to_sqlite` | دالة |
| `بيستو_وتيلس_ميسك_جدولة_كاونتير` | `pystow.utils.misc.tabulate_counter` | دالة |
| `بيستو_وتيلس_ن` | `pystow.utils.n` | دالة |
| `بيستو_وتيلس_هاشينج_جلب_هاش_هيكسديجيست` | `pystow.utils.hashing.get_hash_hexdigest` | دالة |
| `بيستو_وتيلس_هاشينج_جلب_هاشيس` | `pystow.utils.hashing.get_hashes` | دالة |
| `بيستو_وتيلس_هاشينج_جلب_هيكسديجيستس_ريموت` | `pystow.utils.hashing.get_hexdigests_remote` | دالة |
| `بيستو_وتيلس_هاشينج_جلب_وفيندينج_هيكسديجيستس` | `pystow.utils.hashing.get_offending_hexdigests` | دالة |
| `بيستو_وتيلس_هاشينج_ريس_عند_ديجيست_ميسماتش` | `pystow.utils.hashing.raise_on_digest_mismatch` | دالة |
| `بيستو_وتيلس_هاشينج_هيكس_ديجيست_خطأ` | `pystow.utils.hashing.HexDigestError` | دالة |
| `بيستو_وتيلس_هاشينج_هيكس_ديجيست_ميسماتش` | `pystow.utils.hashing.HexDigestMismatch` | دالة |
| `بيستو_وتيلس_هيدير_ميسماتش_خطأ` | `pystow.utils.HeaderMismatchError` | دالة |
| `بيستو_وتيلس_يتيربارس_كسمل` | `pystow.utils.iterparse_xml` | دالة |
| `بيستو_وتيلس_ينسور_ريدم` | `pystow.utils.ensure_readme` | دالة |
| `بيستو_وتيلس_ينف_جلب_أساس` | `pystow.utils.env.get_base` | دالة |
| `بيستو_وتيلس_ينف_جلب_اسم` | `pystow.utils.env.get_name` | دالة |
| `بيستو_وتيلس_ينف_جلب_هوم` | `pystow.utils.env.get_home` | دالة |
| `بيستو_وتيلس_ينف_جيتينف_مسار` | `pystow.utils.env.getenv_path` | دالة |
| `بيستو_وتيلس_ينف_مكدير` | `pystow.utils.env.mkdir` | دالة |
| `بيستو_وتيلس_ينف_موك_هوم` | `pystow.utils.env.mock_home` | دالة |
| `بيستو_وتيلس_ينف_موك_ينفار` | `pystow.utils.env.mock_envvar` | دالة |
| `بيستو_وتيلس_ينف_وس_ابديرس` | `pystow.utils.env.use_appdirs` | دالة |
| `بيستو_وتيلس_يو_تيبينج_جلب_نمط_زوج` | `pystow.utils.io_typing.get_mode_pair` | دالة |
| `بيستو_وتيلس_يو_تيبينج_ينسور_سينسيبل_افتراضي_ينكودينج` | `pystow.utils.io_typing.ensure_sensible_default_encoding` | دالة |
| `بيستو_وتيلس_يو_تيبينج_ينسور_سينسيبل_نيولين` | `pystow.utils.io_typing.ensure_sensible_newline` | دالة |
| `بيستو_وتيلس_يو_تيبينج_ينفاليد_ريبريسينتاتيون_خطأ` | `pystow.utils.io_typing.InvalidRepresentationError` | دالة |
| `بيستو_وتيلس_يو_تيبينج_ينفاليد_وبيراتيون_خطأ` | `pystow.utils.io_typing.InvalidOperationError` | دالة |
| `بيستو_يمبل_مودول` | `pystow.impl.Module` | دالة |
| `بيستو_يمبل_مودول_اربط` | `pystow.impl.Module.join` | دالة |
| `بيستو_يمبل_مودول_افتح` | `pystow.impl.Module.open` | دالة |
| `بيستو_يمبل_مودول_افتح_جز` | `pystow.impl.Module.open_gz` | دالة |
| `بيستو_يمبل_مودول_جوينباث_سقليت` | `pystow.impl.Module.joinpath_sqlite` | دالة |
| `بيستو_يمبل_مودول_حمّل_بيكل` | `pystow.impl.Module.load_pickle` | دالة |
| `بيستو_يمبل_مودول_حمّل_بيكل_جز` | `pystow.impl.Module.load_pickle_gz` | دالة |
| `بيستو_يمبل_مودول_حمّل_جسون` | `pystow.impl.Module.load_json` | دالة |
| `بيستو_يمبل_مودول_حمّل_دف` | `pystow.impl.Module.load_df` | دالة |
| `بيستو_يمبل_مودول_حمّل_ردف` | `pystow.impl.Module.load_rdf` | دالة |
| `بيستو_يمبل_مودول_حمّل_كسمل` | `pystow.impl.Module.load_xml` | دالة |
| `بيستو_يمبل_مودول_حمّل_يامل` | `pystow.impl.Module.load_yaml` | دالة |
| `بيستو_يمبل_مودول_فروم_مفتاح` | `pystow.impl.Module.from_key` | دالة |
| `بيستو_يمبل_مودول_فرّغ_بيكل` | `pystow.impl.Module.dump_pickle` | دالة |
| `بيستو_يمبل_مودول_فرّغ_جسون` | `pystow.impl.Module.dump_json` | دالة |
| `بيستو_يمبل_مودول_فرّغ_دف` | `pystow.impl.Module.dump_df` | دالة |
| `بيستو_يمبل_مودول_فرّغ_ردف` | `pystow.impl.Module.dump_rdf` | دالة |
| `بيستو_يمبل_مودول_فرّغ_كسمل` | `pystow.impl.Module.dump_xml` | دالة |
| `بيستو_يمبل_مودول_مودول` | `pystow.impl.Module.module` | دالة |
| `بيستو_يمبل_مودول_ينسور` | `pystow.impl.Module.ensure` | دالة |
| `بيستو_يمبل_مودول_ينسور_اضمم_دف` | `pystow.impl.Module.ensure_zip_df` | دالة |
| `بيستو_يمبل_مودول_ينسور_اضمم_نب` | `pystow.impl.Module.ensure_zip_np` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح` | `pystow.impl.Module.ensure_open` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_اضمم` | `pystow.impl.Module.ensure_open_zip` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_بز_2` | `pystow.impl.Module.ensure_open_bz2` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_تارفيل` | `pystow.impl.Module.ensure_open_tarfile` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_جز` | `pystow.impl.Module.ensure_open_gz` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_زستد` | `pystow.impl.Module.ensure_open_zstd` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_سقليت` | `pystow.impl.Module.ensure_open_sqlite` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_سقليت_جز` | `pystow.impl.Module.ensure_open_sqlite_gz` | دالة |
| `بيستو_يمبل_مودول_ينسور_افتح_لزما` | `pystow.impl.Module.ensure_open_lzma` | دالة |
| `بيستو_يمبل_مودول_ينسور_بيكل` | `pystow.impl.Module.ensure_pickle` | دالة |
| `بيستو_يمبل_مودول_ينسور_بيكل_جز` | `pystow.impl.Module.ensure_pickle_gz` | دالة |
| `بيستو_يمبل_مودول_ينسور_تار_دف` | `pystow.impl.Module.ensure_tar_df` | دالة |
| `بيستو_يمبل_مودول_ينسور_تار_كسمل` | `pystow.impl.Module.ensure_tar_xml` | دالة |
| `بيستو_يمبل_مودول_ينسور_جسون` | `pystow.impl.Module.ensure_json` | دالة |
| `بيستو_يمبل_مودول_ينسور_جسون_بز_2` | `pystow.impl.Module.ensure_json_bz2` | دالة |
| `بيستو_يمبل_مودول_ينسور_جونزيب` | `pystow.impl.Module.ensure_gunzip` | دالة |
| `بيستو_يمبل_مودول_ينسور_ردف` | `pystow.impl.Module.ensure_rdf` | دالة |
| `بيستو_يمبل_مودول_ينسور_ساوب` | `pystow.impl.Module.ensure_soup` | دالة |
| `بيستو_يمبل_مودول_ينسور_فروم_جوجل` | `pystow.impl.Module.ensure_from_google` | دالة |
| `بيستو_يمبل_مودول_ينسور_فروم_س_3` | `pystow.impl.Module.ensure_from_s3` | دالة |
| `بيستو_يمبل_مودول_ينسور_كسف` | `pystow.impl.Module.ensure_csv` | دالة |
| `بيستو_يمبل_مودول_ينسور_كسمل` | `pystow.impl.Module.ensure_xml` | دالة |
| `بيستو_يمبل_مودول_ينسور_كوستوم` | `pystow.impl.Module.ensure_custom` | دالة |
| `بيستو_يمبل_مودول_ينسور_ونتار` | `pystow.impl.Module.ensure_untar` | دالة |
| `بيستو_يمبل_مودول_ينسور_يامل` | `pystow.impl.Module.ensure_yaml` | دالة |
| `بيستو_يمبل_مودول_ينسور_يكسيل` | `pystow.impl.Module.ensure_excel` | دالة |
| `بيستو_إعداد_ابي_إعداد_HOME_ينفار` | `pystow.config_api.CONFIG_HOME_ENVVAR` | ثابت |
| `بيستو_إعداد_ابي_إعداد_NAME_افتراضي` | `pystow.config_api.CONFIG_NAME_DEFAULT` | ثابت |
| `بيستو_إعداد_ابي_إعداد_NAME_ينفار` | `pystow.config_api.CONFIG_NAME_ENVVAR` | ثابت |
| `بيستو_ابي_TYPE_تشيكينج` | `pystow.api.TYPE_CHECKING` | ثابت |
| `بيستو_ابي_افتراضي_سينتينك_ترانسفورمير_NAME` | `pystow.api.DEFAULT_SENTENCE_TRANSFORMER_NAME` | ثابت |
| `بيستو_جيت_TYPE_تشيكينج` | `pystow.git.TYPE_CHECKING` | ثابت |
| `بيستو_جيثوب_TYPE_تشيكينج` | `pystow.github.TYPE_CHECKING` | ثابت |
| `بيستو_جيثوب_ماكسيموم_سيرتش_PAGE_SIZE` | `pystow.github.MAXIMUM_SEARCH_PAGE_SIZE` | ثابت |
| `بيستو_ذاكرة_مؤقتة_TYPE_تشيكينج` | `pystow.cache.TYPE_CHECKING` | ثابت |
| `بيستو_فيرسيون_فيرسيون` | `pystow.version.VERSION` | ثابت |
| `بيستو_كونستانتس_بيستو_HOME_ينفار` | `pystow.constants.PYSTOW_HOME_ENVVAR` | ثابت |
| `بيستو_كونستانتس_بيستو_NAME_افتراضي` | `pystow.constants.PYSTOW_NAME_DEFAULT` | ثابت |
| `بيستو_كونستانتس_بيستو_NAME_ينفار` | `pystow.constants.PYSTOW_NAME_ENVVAR` | ثابت |
| `بيستو_كونستانتس_بيستو_USE_ابديرس` | `pystow.constants.PYSTOW_USE_APPDIRS` | ثابت |
| `بيستو_كونستانتس_ريدم_TEXT` | `pystow.constants.README_TEXT` | ثابت |
| `بيستو_وتيلس_TYPE_تشيكينج` | `pystow.utils.TYPE_CHECKING` | ثابت |
| `بيستو_وتيلس_بيدانتيك_وتيلس_TYPE_تشيكينج` | `pystow.utils.pydantic_utils.TYPE_CHECKING` | ثابت |
| `بيستو_وتيلس_تكرار_TYPE_تشيكينج` | `pystow.utils.iter.TYPE_CHECKING` | ثابت |
| `بيستو_وتيلس_ريدم_TEXT` | `pystow.utils.README_TEXT` | ثابت |
| `بيستو_وتيلس_ينف_بيستو_HOME_ينفار` | `pystow.utils.env.PYSTOW_HOME_ENVVAR` | ثابت |
| `بيستو_وتيلس_ينف_بيستو_NAME_افتراضي` | `pystow.utils.env.PYSTOW_NAME_DEFAULT` | ثابت |
| `بيستو_وتيلس_ينف_بيستو_NAME_ينفار` | `pystow.utils.env.PYSTOW_NAME_ENVVAR` | ثابت |
| `بيستو_وتيلس_ينف_بيستو_USE_ابديرس` | `pystow.utils.env.PYSTOW_USE_APPDIRS` | ثابت |
| `بيستو_وتيلس_يو_تيبينج_TYPE_تشيكينج` | `pystow.utils.io_typing.TYPE_CHECKING` | ثابت |
| `بيستو_يمبل_TYPE_تشيكينج` | `pystow.impl.TYPE_CHECKING` | ثابت |
