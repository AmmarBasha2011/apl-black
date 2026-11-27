# مكتبة black للغة APL

كلمات عربية للغة APL تلف black, black.brackets, black.cache, black.comments, black.concurrency, black.const, black.debug, black.files, black.handle_ipynb_magics, black.linegen, black.lines, black.mode, black.nodes, black.numerics, black.output, black.parsing, black.ranges, black.report, black.rusty, black.schema, black.strings, black.trans.

## التثبيت

```
عمار مكتبة تحميل black
```

أو من داخل مشروعك:

```apl
استورد black
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها black، black.brackets، black.cache، black.comments، black.concurrency، black.const، black.debug، black.files، black.handle_ipynb_magics، black.linegen، black.lines، black.mode، black.nodes، black.numerics، black.output، black.parsing، black.ranges، black.report، black.rusty، black.schema، black.strings، black.trans، فلازم تكون متسطبة:

```
pip install black black.brackets black.cache black.comments black.concurrency black.const black.debug black.files black.handle_ipynb_magics black.linegen black.lines black.mode black.nodes black.numerics black.output black.parsing black.ranges black.report black.rusty black.schema black.strings black.trans
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بلاك_أسطر_RHS_نتيجة` | `black.lines.RHSResult` | دالة |
| `بلاك_أسطر_أسطر_بلوك` | `black.lines.LinesBlock` | دالة |
| `بلاك_أسطر_أسطر_بلوك_كل_أسطر` | `black.lines.LinesBlock.all_lines` | دالة |
| `بلاك_أسطر_ألحق_ليفيس` | `black.lines.append_leaves` | دالة |
| `بلاك_أسطر_سطر` | `black.lines.Line` | دالة |
| `بلاك_أسطر_سطر_ألحق` | `black.lines.Line.append` | دالة |
| `بلاك_أسطر_سطر_ألحق_ساف` | `black.lines.Line.append_safe` | دالة |
| `بلاك_أسطر_سطر_ألحق_كومينت` | `black.lines.Line.append_comment` | دالة |
| `بلاك_أسطر_سطر_إلى_نص` | `black.lines.line_to_string` | دالة |
| `بلاك_أسطر_سطر_احذف_تريلينج_فاصلة` | `black.lines.Line.remove_trailing_comma` | دالة |
| `بلاك_أسطر_سطر_كلون` | `black.lines.Line.clone` | دالة |
| `بلاك_أسطر_سطر_كومينتس_بعد` | `black.lines.Line.comments_after` | دالة |
| `بلاك_أسطر_سطر_هل_فمت_باس_كونفيرتيد` | `black.lines.Line.is_fmt_pass_converted` | دالة |
| `بلاك_أسطر_سطر_هل_كومبليكس_سوبسكريبت` | `black.lines.Line.is_complex_subscript` | دالة |
| `بلاك_أسطر_سطر_يحتوي_ستاندالون_كومينتس` | `black.lines.Line.contains_standalone_comments` | دالة |
| `بلاك_أسطر_سطر_يحتوي_مولتيبل_نوع_يجنوريس_عند_كورينت_ديبث` | `black.lines.Line.contains_multiple_type_ignores_at_current_depth` | دالة |
| `بلاك_أسطر_سطر_يحتوي_مولتيلين_سترينجس` | `black.lines.Line.contains_multiline_strings` | دالة |
| `بلاك_أسطر_سطر_يحتوي_ونسبليتابل_نوع_يجنور` | `black.lines.Line.contains_unsplittable_type_ignore` | دالة |
| `بلاك_أسطر_سطر_يحتوي_ونكولابسابل_نوع_كومينتس` | `black.lines.Line.contains_uncollapsable_type_comments` | دالة |
| `بلاك_أسطر_سطر_يحتوي_يمبليسيت_مولتيلين_نص_ويث_كومينتس` | `black.lines.Line.contains_implicit_multiline_string_with_comments` | دالة |
| `بلاك_أسطر_سطر_يملك_ماجيك_تريلينج_فاصلة` | `black.lines.Line.has_magic_trailing_comma` | دالة |
| `بلاك_أسطر_سطر_ينوميرات_ويث_طول` | `black.lines.Line.enumerate_with_length` | دالة |
| `بلاك_أسطر_كان_بي_قسّم` | `black.lines.can_be_split` | دالة |
| `بلاك_أسطر_كان_وميت_ينفيسيبل_بارينس` | `black.lines.can_omit_invisible_parens` | دالة |
| `بلاك_أسطر_هل_سطر_شورت_يناوغ` | `black.lines.is_line_short_enough` | دالة |
| `بلاك_أسطر_يمبتي_سطر_تراكير` | `black.lines.EmptyLineTracker` | دالة |
| `بلاك_أسطر_يمبتي_سطر_تراكير_ميب_يمبتي_أسطر` | `black.lines.EmptyLineTracker.maybe_empty_lines` | دالة |
| `بلاك_أسطر_ينوميرات_معكوس` | `black.lines.enumerate_reversed` | دالة |
| `بلاك_اسيرت_ستابل` | `black.assert_stable` | دالة |
| `بلاك_اسيرت_يكويفالينت` | `black.assert_equivalent` | دالة |
| `بلاك_اقرأ_بيبروجيكت_تومل` | `black.read_pyproject_toml` | دالة |
| `بلاك_اكتب_باك` | `black.WriteBack` | دالة |
| `بلاك_اكتب_باك_فروم_كونفيجوراتيون` | `black.WriteBack.from_configuration` | دالة |
| `بلاك_اوتبوت_اوت` | `black.output.out` | دالة |
| `بلاك_اوتبوت_ديف` | `black.output.diff` | دالة |
| `بلاك_اوتبوت_ستيل_اوتبوت` | `black.output.style_output` | دالة |
| `بلاك_اوتبوت_فرّغ_إلى_ملف` | `black.output.dump_to_file` | دالة |
| `بلاك_اوتبوت_كولور_ديف` | `black.output.color_diff` | دالة |
| `بلاك_اوتبوت_يبينب_ديف` | `black.output.ipynb_diff` | دالة |
| `بلاك_اوتبوت_ير` | `black.output.err` | دالة |
| `بلاك_باتشيد_مين` | `black.patched_main` | دالة |
| `بلاك_بارسينج_AST_سافيتي_خطأ` | `black.parsing.ASTSafetyError` | دالة |
| `بلاك_بارسينج_بارس_است` | `black.parsing.parse_ast` | دالة |
| `بلاك_بارسينج_جلب_جرامارس` | `black.parsing.get_grammars` | دالة |
| `بلاك_بارسينج_ساورك_AST_بارس_خطأ` | `black.parsing.SourceASTParseError` | دالة |
| `بلاك_بارسينج_سترينجيفي_است` | `black.parsing.stringify_ast` | دالة |
| `بلاك_بارسينج_ليب_2_إلى_3_بارس` | `black.parsing.lib2to3_parse` | دالة |
| `بلاك_بارسينج_ينفاليد_ينبوت` | `black.parsing.InvalidInput` | دالة |
| `بلاك_براكيتس_أقصى_ديليميتير_بريوريتي_ين_اتوم` | `black.brackets.max_delimiter_priority_in_atom` | دالة |
| `بلاك_براكيتس_براكيت_تراكير` | `black.brackets.BracketTracker` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_أقصى_ديليميتير_بريوريتي` | `black.brackets.BracketTracker.max_delimiter_priority` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_أي_افتح_براكيتس` | `black.brackets.BracketTracker.any_open_brackets` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_أي_افتح_فور_ور_لامبدا` | `black.brackets.BracketTracker.any_open_for_or_lambda` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_جلب_افتح_لسقب` | `black.brackets.BracketTracker.get_open_lsqb` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_ديليميتير_عدد_ويث_بريوريتي` | `black.brackets.BracketTracker.delimiter_count_with_priority` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_مارك` | `black.brackets.BracketTracker.mark` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_ميب_ديكريمينت_بعد_فور_لوب_فاريابل` | `black.brackets.BracketTracker.maybe_decrement_after_for_loop_variable` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_ميب_ديكريمينت_بعد_لامبدا_ارجومينتس` | `black.brackets.BracketTracker.maybe_decrement_after_lambda_arguments` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_ميب_ينكريمينت_فور_لوب_فاريابل` | `black.brackets.BracketTracker.maybe_increment_for_loop_variable` | دالة |
| `بلاك_براكيتس_براكيت_تراكير_ميب_ينكريمينت_لامبدا_ارجومينتس` | `black.brackets.BracketTracker.maybe_increment_lambda_arguments` | دالة |
| `بلاك_براكيتس_براكيت_طابق_خطأ` | `black.brackets.BracketMatchError` | دالة |
| `بلاك_براكيتس_جلب_ليفيس_ينسيد_ماتشينج_براكيتس` | `black.brackets.get_leaves_inside_matching_brackets` | دالة |
| `بلاك_براكيتس_هل_قسّم_بعد_ديليميتير` | `black.brackets.is_split_after_delimiter` | دالة |
| `بلاك_براكيتس_هل_قسّم_قبل_ديليميتير` | `black.brackets.is_split_before_delimiter` | دالة |
| `بلاك_تارجيت_فيرسيون_خيار_رد_نداء` | `black.target_version_option_callback` | دالة |
| `بلاك_ترانس_T_ير` | `black.trans.TErr` | دالة |
| `بلاك_ترانس_أدرج_نص_تشيلد_فاكتوري` | `black.trans.insert_str_child_factory` | دالة |
| `بلاك_ترانس_أساس_نص_سبليتير` | `black.trans.BaseStringSplitter` | دالة |
| `بلاك_ترانس_أساس_نص_سبليتير_دو_سبليتير_طابق` | `black.trans.BaseStringSplitter.do_splitter_match` | دالة |
| `بلاك_ترانس_أساس_نص_سبليتير_دو_طابق` | `black.trans.BaseStringSplitter.do_match` | دالة |
| `بلاك_ترانس_تكرار_فيكسبر_سبانس` | `black.trans.iter_fexpr_spans` | دالة |
| `بلاك_ترانس_فسترينج_يحتوي_يكسبر` | `black.trans.fstring_contains_expr` | دالة |
| `بلاك_ترانس_كانوت_ترانسفورم` | `black.trans.CannotTransform` | دالة |
| `بلاك_ترانس_كوستوم_قسّم` | `black.trans.CustomSplit` | دالة |
| `بلاك_ترانس_كوستوم_قسّم_طبّق_ميكسين` | `black.trans.CustomSplitMapMixin` | دالة |
| `بلاك_ترانس_كوستوم_قسّم_طبّق_ميكسين_أضف_كوستوم_سبليتس` | `black.trans.CustomSplitMapMixin.add_custom_splits` | دالة |
| `بلاك_ترانس_كوستوم_قسّم_طبّق_ميكسين_اسحب_كوستوم_سبليتس` | `black.trans.CustomSplitMapMixin.pop_custom_splits` | دالة |
| `بلاك_ترانس_كوستوم_قسّم_طبّق_ميكسين_يملك_كوستوم_سبليتس` | `black.trans.CustomSplitMapMixin.has_custom_splits` | دالة |
| `بلاك_ترانس_نص_بارسير` | `black.trans.StringParser` | دالة |
| `بلاك_ترانس_نص_بارسير_بارس` | `black.trans.StringParser.parse` | دالة |
| `بلاك_ترانس_نص_بارين_ستريبير` | `black.trans.StringParenStripper` | دالة |
| `بلاك_ترانس_نص_بارين_ستريبير_دو_ترانسفورم` | `black.trans.StringParenStripper.do_transform` | دالة |
| `بلاك_ترانس_نص_بارين_ستريبير_دو_طابق` | `black.trans.StringParenStripper.do_match` | دالة |
| `بلاك_ترانس_نص_بارين_غلاف` | `black.trans.StringParenWrapper` | دالة |
| `بلاك_ترانس_نص_بارين_غلاف_دو_ترانسفورم` | `black.trans.StringParenWrapper.do_transform` | دالة |
| `بلاك_ترانس_نص_بارين_غلاف_دو_سبليتير_طابق` | `black.trans.StringParenWrapper.do_splitter_match` | دالة |
| `بلاك_ترانس_نص_ترانسفورمير` | `black.trans.StringTransformer` | دالة |
| `بلاك_ترانس_نص_ترانسفورمير_دو_ترانسفورم` | `black.trans.StringTransformer.do_transform` | دالة |
| `بلاك_ترانس_نص_ترانسفورمير_دو_طابق` | `black.trans.StringTransformer.do_match` | دالة |
| `بلاك_ترانس_نص_سبليتير` | `black.trans.StringSplitter` | دالة |
| `بلاك_ترانس_نص_سبليتير_دو_ترانسفورم` | `black.trans.StringSplitter.do_transform` | دالة |
| `بلاك_ترانس_نص_سبليتير_دو_سبليتير_طابق` | `black.trans.StringSplitter.do_splitter_match` | دالة |
| `بلاك_ترانس_نص_ميرجير` | `black.trans.StringMerger` | دالة |
| `بلاك_ترانس_نص_ميرجير_دو_ترانسفورم` | `black.trans.StringMerger.do_transform` | دالة |
| `بلاك_ترانس_نص_ميرجير_دو_طابق` | `black.trans.StringMerger.do_match` | دالة |
| `بلاك_ترانس_هاندل_هل_سيمبل_لوك_وب_بريف` | `black.trans.handle_is_simple_look_up_prev` | دالة |
| `بلاك_ترانس_هاندل_هل_سيمبل_لوكوب_فوروارد` | `black.trans.handle_is_simple_lookup_forward` | دالة |
| `بلاك_ترانس_هل_فاليد_فهرس_فاكتوري` | `black.trans.is_valid_index_factory` | دالة |
| `بلاك_ترانس_هل_يكسبريسيون_تشينيد` | `black.trans.is_expression_chained` | دالة |
| `بلاك_ترانس_هوج_بوير_وب` | `black.trans.hug_power_op` | دالة |
| `بلاك_تشيك_ستابيليتي_اند_يكويفالينك` | `black.check_stability_and_equivalence` | دالة |
| `بلاك_جلب_ساورسيس` | `black.get_sources` | دالة |
| `بلاك_جلب_فوتور_يمبورتس` | `black.get_future_imports` | دالة |
| `بلاك_جلب_فيتوريس_وسيد` | `black.get_features_used` | دالة |
| `بلاك_ديبوج_ديبوج_فيسيتور` | `black.debug.DebugVisitor` | دالة |
| `بلاك_ديبوج_ديبوج_فيسيتور_اوت` | `black.debug.DebugVisitor.out` | دالة |
| `بلاك_ديبوج_ديبوج_فيسيتور_شو` | `black.debug.DebugVisitor.show` | دالة |
| `بلاك_ديبوج_ديبوج_فيسيتور_فيسيت_افتراضي` | `black.debug.DebugVisitor.visit_default` | دالة |
| `بلاك_ديتيكت_تارجيت_فيرسيونس` | `black.detect_target_versions` | دالة |
| `بلاك_ديكود_بايتات` | `black.decode_bytes` | دالة |
| `بلاك_ذاكرة_مؤقتة_جلب_ذاكرة_مؤقتة_دير` | `black.cache.get_cache_dir` | دالة |
| `بلاك_ذاكرة_مؤقتة_جلب_ذاكرة_مؤقتة_ملف` | `black.cache.get_cache_file` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة` | `black.cache.Cache` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة_اقرأ` | `black.cache.Cache.read` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة_اكتب` | `black.cache.Cache.write` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة_جلب_ملف_بيانات` | `black.cache.Cache.get_file_data` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة_فيلتيريد_مخزّن` | `black.cache.Cache.filtered_cached` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة_هاش_ديجيست` | `black.cache.Cache.hash_digest` | دالة |
| `بلاك_ذاكرة_مؤقتة_ذاكرة_مؤقتة_هل_تشانجيد` | `black.cache.Cache.is_changed` | دالة |
| `بلاك_ذاكرة_مؤقتة_ملف_بيانات` | `black.cache.FileData` | دالة |
| `بلاك_رانجيس_ادجوستيد_أسطر` | `black.ranges.adjusted_lines` | دالة |
| `بلاك_رانجيس_بارس_سطر_رانجيس` | `black.ranges.parse_line_ranges` | دالة |
| `بلاك_رانجيس_سانيتيزيد_أسطر` | `black.ranges.sanitized_lines` | دالة |
| `بلاك_رانجيس_كونفيرت_ونتشانجيد_أسطر` | `black.ranges.convert_unchanged_lines` | دالة |
| `بلاك_رانجيس_هل_فاليد_سطر_مدى` | `black.ranges.is_valid_line_range` | دالة |
| `بلاك_روستي_وك` | `black.rusty.Ok` | دالة |
| `بلاك_روستي_وك_وك` | `black.rusty.Ok.ok` | دالة |
| `بلاك_روستي_ير` | `black.rusty.Err` | دالة |
| `بلاك_روستي_ير_ير` | `black.rusty.Err.err` | دالة |
| `بلاك_ري_كومبيل_ميب_فيربوس` | `black.re_compile_maybe_verbose` | دالة |
| `بلاك_ريبورت_تشانجيد` | `black.report.Changed` | دالة |
| `بلاك_ريبورت_ريبورت` | `black.report.Report` | دالة |
| `بلاك_ريبورت_ريبورت_اكتب_جيثوب_اوتبوتس` | `black.report.Report.write_github_outputs` | دالة |
| `بلاك_ريبورت_ريبورت_دون` | `black.report.Report.done` | دالة |
| `بلاك_ريبورت_ريبورت_فيليد` | `black.report.Report.failed` | دالة |
| `بلاك_ريبورت_ريبورت_مسار_يجنوريد` | `black.report.Report.path_ignored` | دالة |
| `بلاك_ريبورت_نوثينج_تشانجيد` | `black.report.NothingChanged` | دالة |
| `بلاك_ريفورمات_كود` | `black.reformat_code` | دالة |
| `بلاك_ريفورمات_واحد` | `black.reformat_one` | دالة |
| `بلاك_سبيلتشيك_بيبروجيكت_تومل_مفاتيح` | `black.spellcheck_pyproject_toml_keys` | دالة |
| `بلاك_سترينجس_أسطر_ويث_ليدينج_تابس_يكسبانديد` | `black.strings.lines_with_leading_tabs_expanded` | دالة |
| `بلاك_سترينجس_اسيرت_هل_ليف_نص` | `black.strings.assert_is_leaf_string` | دالة |
| `بلاك_سترينجس_جلب_نص_بريفيكس` | `black.strings.get_string_prefix` | دالة |
| `بلاك_سترينجس_سوب_تويك` | `black.strings.sub_twice` | دالة |
| `بلاك_سترينجس_عدد_تشارس_ين_ويدث` | `black.strings.count_chars_in_width` | دالة |
| `بلاك_سترينجس_فيكس_مولتيلين_دوكسترينج` | `black.strings.fix_multiline_docstring` | دالة |
| `بلاك_سترينجس_نص_ويدث` | `black.strings.str_width` | دالة |
| `بلاك_سترينجس_نورماليز_فسترينج_كوتيس` | `black.strings.normalize_fstring_quotes` | دالة |
| `بلاك_سترينجس_نورماليز_نص_بريفيكس` | `black.strings.normalize_string_prefix` | دالة |
| `بلاك_سترينجس_نورماليز_نص_كوتيس` | `black.strings.normalize_string_quotes` | دالة |
| `بلاك_سترينجس_نورماليز_ونيكود_يسكاب_سيكوينسيس` | `black.strings.normalize_unicode_escape_sequences` | دالة |
| `بلاك_سترينجس_يملك_تريبل_كوتيس` | `black.strings.has_triple_quotes` | دالة |
| `بلاك_ستشيما_جلب_ستشيما` | `black.schema.get_schema` | دالة |
| `بلاك_فاليدات_ريجيكس` | `black.validate_regex` | دالة |
| `بلاك_فاليدات_ميتاداتا` | `black.validate_metadata` | دالة |
| `بلاك_فورمات_ستدين_إلى_ستداوت` | `black.format_stdin_to_stdout` | دالة |
| `بلاك_فورمات_سيل` | `black.format_cell` | دالة |
| `بلاك_فورمات_ملف_كونتينتس` | `black.format_file_contents` | دالة |
| `بلاك_فورمات_ملف_ين_بلاك` | `black.format_file_in_place` | دالة |
| `بلاك_فورمات_نص` | `black.format_str` | دالة |
| `بلاك_فورمات_يبينب_نص` | `black.format_ipynb_string` | دالة |
| `بلاك_فيليس_بارس_بيبروجيكت_تومل` | `black.files.parse_pyproject_toml` | دالة |
| `بلاك_فيليس_بارس_ريق_بيثون_سبيسيفير` | `black.files.parse_req_python_specifier` | دالة |
| `بلاك_فيليس_بارس_ريق_بيثون_فيرسيون` | `black.files.parse_req_python_version` | دالة |
| `بلاك_فيليس_بيست_يفورت_ريلاتيف_مسار` | `black.files.best_effort_relative_path` | دالة |
| `بلاك_فيليس_جد_بروجيكت_روت` | `black.files.find_project_root` | دالة |
| `بلاك_فيليس_جد_بيبروجيكت_تومل` | `black.files.find_pyproject_toml` | دالة |
| `بلاك_فيليس_جين_بيثون_فيليس` | `black.files.gen_python_files` | دالة |
| `بلاك_فيليس_ريسولفيس_اوتسيد_روت_ور_كانوت_حالة` | `black.files.resolves_outside_root_or_cannot_stat` | دالة |
| `بلاك_فيليس_ستريب_سبيسيفير_ضبط` | `black.files.strip_specifier_set` | دالة |
| `بلاك_فيليس_مسار_هل_يكسكلوديد` | `black.files.path_is_excluded` | دالة |
| `بلاك_فيليس_وراب_تدفق_فور_نوافذ` | `black.files.wrap_stream_for_windows` | دالة |
| `بلاك_فيليس_ينفير_تارجيت_فيرسيون` | `black.files.infer_target_version` | دالة |
| `بلاك_كومينتس_بروتو_كومينت` | `black.comments.ProtoComment` | دالة |
| `بلاك_كومينتس_تشيلدرين_يحتوي_فمت_عند` | `black.comments.children_contains_fmt_on` | دالة |
| `بلاك_كومينتس_جينيرات_كومينتس` | `black.comments.generate_comments` | دالة |
| `بلاك_كومينتس_جينيرات_يجنوريد_نوديس` | `black.comments.generate_ignored_nodes` | دالة |
| `بلاك_كومينتس_كونفيرت_واحد_فمت_وف_زوج` | `black.comments.convert_one_fmt_off_pair` | دالة |
| `بلاك_كومينتس_ماك_كومينت` | `black.comments.make_comment` | دالة |
| `بلاك_كومينتس_نورماليز_تريلينج_بريفيكس` | `black.comments.normalize_trailing_prefix` | دالة |
| `بلاك_كومينتس_نورماليز_فمت_وف` | `black.comments.normalize_fmt_off` | دالة |
| `بلاك_كومينتس_هل_فمت_عند` | `black.comments.is_fmt_on` | دالة |
| `بلاك_كومينتس_يحتوي_براجما_كومينت` | `black.comments.contains_pragma_comment` | دالة |
| `بلاك_كومينتس_يحتوي_فمت_ديريكتيف` | `black.comments.contains_fmt_directive` | دالة |
| `بلاك_كونكورينسي_ريفورمات_كثير` | `black.concurrency.reformat_many` | دالة |
| `بلاك_كونكورينسي_ستشيدول_فورماتينج` | `black.concurrency.schedule_formatting` | دالة |
| `بلاك_كونكورينسي_شوتدون` | `black.concurrency.shutdown` | دالة |
| `بلاك_كونكورينسي_كانسيل` | `black.concurrency.cancel` | دالة |
| `بلاك_كونكورينسي_ميب_وس_وفلوب` | `black.concurrency.maybe_use_uvloop` | دالة |
| `بلاك_لينيجين_احذف_اويت_بارينس` | `black.linegen.remove_await_parens` | دالة |
| `بلاك_لينيجين_احذف_ويث_بارينس` | `black.linegen.remove_with_parens` | دالة |
| `بلاك_لينيجين_براكيت_قسّم_بويلد_سطر` | `black.linegen.bracket_split_build_line` | دالة |
| `بلاك_لينيجين_براكيت_قسّم_سوكسيديد_ور_ريس` | `black.linegen.bracket_split_succeeded_or_raise` | دالة |
| `بلاك_لينيجين_ترانسفورم_سطر` | `black.linegen.transform_line` | دالة |
| `بلاك_لينيجين_جينيرات_تريليرس_إلى_وميت` | `black.linegen.generate_trailers_to_omit` | دالة |
| `بلاك_لينيجين_دونت_ينكريس_يندينتاتيون` | `black.linegen.dont_increase_indentation` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور` | `black.linegen.LineGenerator` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_سطر` | `black.linegen.LineGenerator.line` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_SEMI` | `black.linegen.LineGenerator.visit_SEMI` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_اتوم` | `black.linegen.LineGenerator.visit_atom` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_اسينك_ستمت` | `black.linegen.LineGenerator.visit_async_stmt` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_افتراضي` | `black.linegen.LineGenerator.visit_default` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_بوير` | `black.linegen.LineGenerator.visit_power` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_تسترينج` | `black.linegen.LineGenerator.visit_tstring` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_تنام` | `black.linegen.LineGenerator.visit_tname` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_تيست` | `black.linegen.LineGenerator.visit_test` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_ديدينت` | `black.linegen.LineGenerator.visit_DEDENT` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_ديكتسيتماكير` | `black.linegen.LineGenerator.visit_dictsetmaker` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_ديكوراتورس` | `black.linegen.LineGenerator.visit_decorators` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_رقم` | `black.linegen.LineGenerator.visit_NUMBER` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_ستاندالون_كومينت` | `black.linegen.LineGenerator.visit_STANDALONE_COMMENT` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_ستمت` | `black.linegen.LineGenerator.visit_stmt` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_سويت` | `black.linegen.LineGenerator.visit_suite` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_سيمبل_ستمت` | `black.linegen.LineGenerator.visit_simple_stmt` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_طابق_كاس` | `black.linegen.LineGenerator.visit_match_case` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_عامل` | `black.linegen.LineGenerator.visit_factor` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_فسترينج` | `black.linegen.LineGenerator.visit_fstring` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_فونكديف` | `black.linegen.LineGenerator.visit_funcdef` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_كومب_فور` | `black.linegen.LineGenerator.visit_comp_for` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_نص` | `black.linegen.LineGenerator.visit_STRING` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_ولد_كومب_فور` | `black.linegen.LineGenerator.visit_old_comp_for` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_يندماركير` | `black.linegen.LineGenerator.visit_ENDMARKER` | دالة |
| `بلاك_لينيجين_سطر_جينيراتور_فيسيت_يندينت` | `black.linegen.LineGenerator.visit_INDENT` | دالة |
| `بلاك_لينيجين_شاولد_قسّم_سطر` | `black.linegen.should_split_line` | دالة |
| `بلاك_لينيجين_شاولد_قسّم_فونكديف_ويث_رهس` | `black.linegen.should_split_funcdef_with_rhs` | دالة |
| `بلاك_لينيجين_شغّل_ترانسفورمير` | `black.linegen.run_transformer` | دالة |
| `بلاك_لينيجين_كانوت_قسّم` | `black.linegen.CannotSplit` | دالة |
| `بلاك_لينيجين_ميب_ماك_بارينس_ينفيسيبل_ين_اتوم` | `black.linegen.maybe_make_parens_invisible_in_atom` | دالة |
| `بلاك_لينيجين_نورماليز_ينفيسيبل_بارينس` | `black.linegen.normalize_invisible_parens` | دالة |
| `بلاك_لينيجين_يسار_هاند_قسّم` | `black.linegen.left_hand_split` | دالة |
| `بلاك_لينيجين_يمين_هاند_قسّم` | `black.linegen.right_hand_split` | دالة |
| `بلاك_لينيجين_يمين_هاند_قسّم_ويث_وميتس` | `black.linegen.right_hand_split_with_omits` | دالة |
| `بلاك_نمط_بريفيو` | `black.mode.Preview` | دالة |
| `بلاك_نمط_تارجيت_فيرسيون` | `black.mode.TargetVersion` | دالة |
| `بلاك_نمط_تارجيت_فيرسيون_بريتي` | `black.mode.TargetVersion.pretty` | دالة |
| `بلاك_نمط_سوبورتس_فيتور` | `black.mode.supports_feature` | دالة |
| `بلاك_نمط_فيتور` | `black.mode.Feature` | دالة |
| `بلاك_نمط_نمط` | `black.mode.Mode` | دالة |
| `بلاك_نمط_نمط_جلب_ذاكرة_مؤقتة_مفتاح` | `black.mode.Mode.get_cache_key` | دالة |
| `بلاك_نوديس_آخر_ليف` | `black.nodes.last_leaf` | دالة |
| `بلاك_نوديس_أول_ليف` | `black.nodes.first_leaf` | دالة |
| `بلاك_نوديس_أول_ليف_من` | `black.nodes.first_leaf_of` | دالة |
| `بلاك_نوديس_بارينت_نوع` | `black.nodes.parent_type` | دالة |
| `بلاك_نوديس_بريسيدينج_ليف` | `black.nodes.preceding_leaf` | دالة |
| `بلاك_نوديس_بريف_سيبلينجس_ار` | `black.nodes.prev_siblings_are` | دالة |
| `بلاك_نوديس_تشيلد_تواردس` | `black.nodes.child_towards` | دالة |
| `بلاك_نوديس_جلب_انوتاتيون_نوع` | `black.nodes.get_annotation_type` | دالة |
| `بلاك_نوديس_ريبلاك_تشيلد` | `black.nodes.replace_child` | دالة |
| `بلاك_نوديس_فسترينج_تسترينج_إلى_نص` | `black.nodes.fstring_tstring_to_string` | دالة |
| `بلاك_نوديس_فورثيست_انسيستور_ويث_آخر_ليف` | `black.nodes.furthest_ancestor_with_last_leaf` | دالة |
| `بلاك_نوديس_فيسيتور` | `black.nodes.Visitor` | دالة |
| `بلاك_نوديس_فيسيتور_فيسيت` | `black.nodes.Visitor.visit` | دالة |
| `بلاك_نوديس_فيسيتور_فيسيت_افتراضي` | `black.nodes.Visitor.visit_default` | دالة |
| `بلاك_نوديس_كونتينير_من` | `black.nodes.container_of` | دالة |
| `بلاك_نوديس_ماك_سيمبل_بريفيكس` | `black.nodes.make_simple_prefix` | دالة |
| `بلاك_نوديس_هل_اتوم_ويث_ينفيسيبل_بارينس` | `black.nodes.is_atom_with_invisible_parens` | دالة |
| `بلاك_نوديس_هل_اريث_ليك` | `black.nodes.is_arith_like` | دالة |
| `بلاك_نوديس_هل_اسم_توكين` | `black.nodes.is_name_token` | دالة |
| `بلاك_نوديس_هل_اسينك_ستمت_ور_فونكديف` | `black.nodes.is_async_stmt_or_funcdef` | دالة |
| `بلاك_نوديس_هل_بارينت_فونكتيون_ور_كلاس` | `black.nodes.is_parent_function_or_class` | دالة |
| `بلاك_نوديس_هل_جزء_من_انوتاتيون` | `black.nodes.is_part_of_annotation` | دالة |
| `بلاك_نوديس_هل_جينيراتور` | `black.nodes.is_generator` | دالة |
| `بلاك_نوديس_هل_دوكسترينج` | `black.nodes.is_docstring` | دالة |
| `بلاك_نوديس_هل_ربار_توكين` | `black.nodes.is_rpar_token` | دالة |
| `بلاك_نوديس_هل_رقم_توكين` | `black.nodes.is_number_token` | دالة |
| `بلاك_نوديس_هل_ستوب_بودي` | `black.nodes.is_stub_body` | دالة |
| `بلاك_نوديس_هل_ستوب_سويت` | `black.nodes.is_stub_suite` | دالة |
| `بلاك_نوديس_هل_سيمبل_مزخرف_تريلير` | `black.nodes.is_simple_decorator_trailer` | دالة |
| `بلاك_نوديس_هل_سيمبل_مزخرف_يكسبريسيون` | `black.nodes.is_simple_decorator_expression` | دالة |
| `بلاك_نوديس_هل_سيمبل_يكسبونينتياتيون` | `black.nodes.is_simple_exponentiation` | دالة |
| `بلاك_نوديس_هل_صف` | `black.nodes.is_tuple` | دالة |
| `بلاك_نوديس_هل_صف_كونتينينج_ستار` | `black.nodes.is_tuple_containing_star` | دالة |
| `بلاك_نوديس_هل_صف_كونتينينج_والروس` | `black.nodes.is_tuple_containing_walrus` | دالة |
| `بلاك_نوديس_هل_فارارج` | `black.nodes.is_vararg` | دالة |
| `بلاك_نوديس_هل_فسترينج` | `black.nodes.is_fstring` | دالة |
| `بلاك_نوديس_هل_لبار_توكين` | `black.nodes.is_lpar_token` | دالة |
| `بلاك_نوديس_هل_مولتيلين_نص` | `black.nodes.is_multiline_string` | دالة |
| `بلاك_نوديس_هل_نوع_كومينت` | `black.nodes.is_type_comment` | دالة |
| `بلاك_نوديس_هل_نوع_كومينت_نص` | `black.nodes.is_type_comment_string` | دالة |
| `بلاك_نوديس_هل_نوع_يجنور_كومينت` | `black.nodes.is_type_ignore_comment` | دالة |
| `بلاك_نوديس_هل_نوع_يجنور_كومينت_نص` | `black.nodes.is_type_ignore_comment_string` | دالة |
| `بلاك_نوديس_هل_واحد_تسلسل_بيتوين` | `black.nodes.is_one_sequence_between` | دالة |
| `بلاك_نوديس_هل_واحد_صف` | `black.nodes.is_one_tuple` | دالة |
| `بلاك_نوديس_هل_والروس_اسيجنمينت` | `black.nodes.is_walrus_assignment` | دالة |
| `بلاك_نوديس_هل_ويث_ور_اسينك_ويث_ستمت` | `black.nodes.is_with_or_async_with_stmt` | دالة |
| `بلاك_نوديس_هل_يلد` | `black.nodes.is_yield` | دالة |
| `بلاك_نوديس_هل_يمبتي_بار` | `black.nodes.is_empty_par` | دالة |
| `بلاك_نوديس_هل_يمبتي_ربار` | `black.nodes.is_empty_rpar` | دالة |
| `بلاك_نوديس_هل_يمبتي_صف` | `black.nodes.is_empty_tuple` | دالة |
| `بلاك_نوديس_هل_يمبتي_لبار` | `black.nodes.is_empty_lpar` | دالة |
| `بلاك_نوديس_هل_يمبورت` | `black.nodes.is_import` | دالة |
| `بلاك_نوديس_وراب_ين_بارينثيسيس` | `black.nodes.wrap_in_parentheses` | دالة |
| `بلاك_نوديس_ونوراب_سينجليتون_بارينثيسيس` | `black.nodes.unwrap_singleton_parenthesis` | دالة |
| `بلاك_نوديس_وهيتيسباك` | `black.nodes.whitespace` | دالة |
| `بلاك_نوديس_يملك_سيبلينج_ويث_نوع` | `black.nodes.has_sibling_with_type` | دالة |
| `بلاك_نوديس_ينسور_فيسيبل` | `black.nodes.ensure_visible` | دالة |
| `بلاك_نوميريكس_فورمات_عشري_ور_صحيح_نص` | `black.numerics.format_float_or_int_string` | دالة |
| `بلاك_نوميريكس_فورمات_علمي_نوتاتيون` | `black.numerics.format_scientific_notation` | دالة |
| `بلاك_نوميريكس_فورمات_كومبليكس_رقم` | `black.numerics.format_complex_number` | دالة |
| `بلاك_نوميريكس_فورمات_هيكس` | `black.numerics.format_hex` | دالة |
| `بلاك_نوميريكس_نورماليز_نوميريك_ليتيرال` | `black.numerics.normalize_numeric_literal` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_إنشاء_توكين` | `black.handle_ipynb_magics.create_token` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_احذف_تريلينج_سيميكولون` | `black.handle_ipynb_magics.remove_trailing_semicolon` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_بوت_تريلينج_سيميكولون_باك` | `black.handle_ipynb_magics.put_trailing_semicolon_back` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_جلب_توكين` | `black.handle_ipynb_magics.get_token` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ريبلاسيمينت` | `black.handle_ipynb_magics.Replacement` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ريبلاك_سيل_ماجيكس` | `black.handle_ipynb_magics.replace_cell_magics` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ريبلاك_ماجيكس` | `black.handle_ipynb_magics.replace_magics` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_سيل_ماجيك` | `black.handle_ipynb_magics.CellMagic` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_سيل_ماجيك_فيندير` | `black.handle_ipynb_magics.CellMagicFinder` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_سيل_ماجيك_فيندير_فيسيت_يكسبر` | `black.handle_ipynb_magics.CellMagicFinder.visit_Expr` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_فاليدات_سيل` | `black.handle_ipynb_magics.validate_cell` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ماجيك_فيندير` | `black.handle_ipynb_magics.MagicFinder` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ماجيك_فيندير_فيسيت_اسيجن` | `black.handle_ipynb_magics.MagicFinder.visit_Assign` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ماجيك_فيندير_فيسيت_يكسبر` | `black.handle_ipynb_magics.MagicFinder.visit_Expr` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ماسك_سيل` | `black.handle_ipynb_magics.mask_cell` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_وفسيت_اند_ماجيك` | `black.handle_ipynb_magics.OffsetAndMagic` | دالة |
| `بلاك_هاندل_يبينب_ماجيكس_ونماسك_سيل` | `black.handle_ipynb_magics.unmask_cell` | دالة |
| `بلاك_هل_ونباكينج_كومبريهينسيون` | `black.is_unpacking_comprehension` | دالة |
| `بلاك_ينابل_ونستابل_فيتور_رد_نداء` | `black.enable_unstable_feature_callback` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `black_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي black، black.brackets، black.cache، black.comments، black.concurrency، black.const، black.debug، black.files، black.handle_ipynb_magics، black.linegen، black.lines، black.mode، black.nodes، black.numerics، black.output، black.parsing، black.ranges، black.report، black.rusty، black.schema، black.strings، black.trans، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
