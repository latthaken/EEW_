# Graph Report - code  (2026-12-12)

## Corpus Check
- 26 files · ~41,796 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 562 nodes · 1314 edges · 23 communities (22 shown, 1 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 29 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `58e8fe64`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- run_intensity.py
- map_plot.py
- intensity.py
- pipeline.py
- p_wave.py
- 4. magnitude.py — ขนาดแผ่นดินไหว
- haversine_km
- make_mmi_map
- 3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว
- run_validation.py
- run_magnitude.py
- run_s_wave.py
- magnitude.py
- eew_system.py
- EEWSystem
- signal_utils.py
- build_sites
- _correction_fit
- simulate
- plot_mmi_map
- _mmi_on_grid
- observed
- README.md

## God Nodes (most connected - your core abstractions)
1. `haversine_km()` - 37 edges
2. `locate_event()` - 23 edges
3. `pyplot()` - 20 edges
4. `phase_travel_time()` - 19 edges
5. `detect_p_wave()` - 18 edges
6. `predict_arrival()` - 18 edges
7. `azimuth_deg()` - 18 edges
8. `bandpass()` - 15 edges
9. `load_station_txt()` - 15 edges
10. `make_map()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `ข้อมูล` --references--> `check_time_coverage()`  [INFERRED]
  CLAUDE.md → pipeline.py
- `ข้อควรระวังเวลาแก้โค้ด` --references--> `p_window_motion()`  [INFERRED]
  CLAUDE.md → magnitude.py
- `3.11 หาความลึกแบบมีเงื่อนไข — `refine_depth`` --references--> `refine_depth()`  [INFERRED]
  EEW_formulas.md → pipeline.py
- `การเตือนและ teleseism` --references--> `shear_check()`  [INFERRED]
  CLAUDE.md → run_intensity.py
- `ลำดับการทำงาน (pipeline)` --references--> `plot_mmi_map()`  [INFERRED]
  CLAUDE.md → run_intensity.py

## Import Cycles
- None detected.

## Communities (23 total, 1 thin omitted)

### Community 0 - "run_intensity.py"
Cohesion: 0.22
Nodes (15): detail_report(), _epi_html(), lead_text(), main(), make_map(), make_station_map(), method_text(), _mmi_txt() (+7 more)

### Community 1 - "map_plot.py"
Cohesion: 0.06
Nodes (25): _circle_coords(), _finish(), _great_circle(), _kml_color(), make_multi_station_map(), make_travel_map(), _new_map(), _plain() (+17 more)

### Community 2 - "intensity.py"
Cohesion: 0.14
Nodes (11): action_text(), distance_to_trace_km(), fault_distance_from_hypo(), ipe_allen2012(), mmi_class(), mmi_from_pgv(), mmi_slope(), _predict_core() (+3 more)

### Community 3 - "pipeline.py"
Cohesion: 0.06
Nodes (33): 3.5 Geiger's method บนผิวโลกทรงกลม + โลก 2 ชั้น (`geiger_locate_2layer`), azimuthal_gap(), geiger_locate_2layer(), observations(), phase_name(), pick_weight(), predict_arrival(), _as_folder() (+25 more)

### Community 4 - "p_wave.py"
Cohesion: 0.12
Nodes (11): aic_pick(), allen_cf(), _cfg(), first_motion(), first_real_trigger(), first_sustained(), is_sustained(), _noise_window() (+3 more)

### Community 5 - "4. magnitude.py — ขนาดแผ่นดินไหว"
Cohesion: 0.06
Nodes (35): 0. signal_utils.py — ฟังก์ชันพื้นฐาน, 1.1 Characteristic Function ของ Allen (1978), 1.2 STA/LTA, 1.3 กันการ trigger บน noise burst (รถวิ่งผ่าน ประตูปิด ฯลฯ), 1.4 ปรับเวลาให้แม่นด้วย AIC (Maeda, 1985) — 2 รอบ, 1.5 คุณภาพ pick (แบบ Hypoinverse, Klein 2002), 1.6 ทิศการเคลื่อนที่แรก (First motion), 1.7 Pick คลื่น P ในหน้าต่าง (re-pick หลังรู้ตำแหน่งคร่าว ๆ) (+27 more)

### Community 6 - "haversine_km"
Cohesion: 0.07
Nodes (27): tcalc(), phase_travel_time(), travel_time_2layer(), delta_from_differential(), scan_locate(), cost(), shear_check(), blind_zone_km() (+19 more)

### Community 7 - "make_mmi_map"
Cohesion: 0.21
Nodes (6): _add_rupture(), make_mmi_map(), make_station_mmi_map(), _mmi_label(), mmi_level(), _station_table()

### Community 8 - "3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว"
Cohesion: 0.08
Nodes (21): CLAUDE.md — โปรเจ็ค EEW (Earthquake Early Warning) สำหรับประเทศไทย, Graphify, graphify, การรัน, ข้อควรระวังเวลาแก้โค้ด, ข้อมูล, ค่าตั้งต้น, หลักการออกแบบ (+13 more)

### Community 9 - "run_validation.py"
Cohesion: 0.12
Nodes (15): check_units(), detect_sensor_type(), detect_station_type(), load_station_txt(), _parse_time(), _add_error(), _add_lead(), _epoch() (+7 more)

### Community 10 - "run_magnitude.py"
Cohesion: 0.08
Nodes (33): ลำดับการทำงาน (pipeline), find_station_file(), resolve_data_path(), _search_folders(), make_magnitude_map(), city_lines(), compute(), covers() (+25 more)

### Community 11 - "run_s_wave.py"
Cohesion: 0.23
Nodes (7): detect_p_wave(), main(), to_utc(), main(), _pick_s_with_hypo(), pick_s_window(), pyplot()

### Community 12 - "magnitude.py"
Cohesion: 0.06
Nodes (26): _bb_response(), broadband_velocity(), _butter_mag(), choose_preferred(), _clip(), _distance_factor(), magnitude_from_pd(), magnitude_from_tauc() (+18 more)

### Community 13 - "eew_system.py"
Cohesion: 0.17
Nodes (3): alert_level(), rotate_ne_rt(), s_quality()

### Community 14 - "EEWSystem"
Cohesion: 0.17
Nodes (4): EEWSystem, main(), make_station_record(), _wavelet()

### Community 15 - "signal_utils.py"
Cohesion: 0.18
Nodes (6): plot_record_section(), acc_to_disp(), acc_to_vel(), bandpass(), integrate(), thai_font()

### Community 16 - "build_sites"
Cohesion: 0.17
Nodes (7): build_sites(), compute(), select_rupture(), site_rjb(), station_csv(), station_sensor(), station_vs30()

### Community 17 - "_correction_fit"
Cohesion: 0.20
Nodes (8): _base(), _candidates(), _correction_fit(), _fit(), _mmi_rings(), model_corr(), _robust_trend(), site_corr()

### Community 18 - "simulate"
Cohesion: 0.24
Nodes (6): การเตือนและ teleseism, correction_model(), flag_gross_outliers(), location_at(), magnitude_at(), simulate()

### Community 19 - "plot_mmi_map"
Cohesion: 0.20
Nodes (5): _halo(), _load_land(), plot_mmi_map(), rupture_info(), _usgs_reference()

### Community 20 - "_mmi_on_grid"
Cohesion: 0.25
Nodes (4): mmi_field(), _mmi_on_grid(), _mmi_rgba(), _trace_dist_grid()

### Community 21 - "observed"
Cohesion: 0.33
Nodes (3): despike(), is_clipped(), observed()

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` connect `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` to `pipeline.py`, `4. magnitude.py — ขนาดแผ่นดินไหว`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._
- **Should `map_plot.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06328320802005012 - nodes in this community are weakly interconnected._
- **Why does `สูตรที่ใช้ในระบบ EEW (Earthquake Early Warning) — ฉบับปรับปรุง` connect `4. magnitude.py — ขนาดแผ่นดินไหว` to `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`?**
  _High betweenness centrality (0.120) - this node is a cross-community bridge._
- **Should `intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.13768115942028986 - nodes in this community are weakly interconnected._
- **Why does `geiger_locate_2layer()` connect `pipeline.py` to `run_intensity.py`, `intensity.py`, `haversine_km`, `eew_system.py`, `EEWSystem`, `simulate`?**
  _High betweenness centrality (0.099) - this node is a cross-community bridge._
- **Should `pipeline.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06497175141242938 - nodes in this community are weakly interconnected._
- **Should `p_wave.py` be split into smaller, more focused modules?**
  _Cohesion score 0.11956521739130435 - nodes in this community are weakly interconnected._