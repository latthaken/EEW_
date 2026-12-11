# Graph Report - code  (2026-12-11)

## Corpus Check
- 26 files · ~41,638 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 563 nodes · 1295 edges · 18 communities (17 shown, 1 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 27 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `fdd00c21`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- run_intensity.py
- map_plot.py
- intensity.py
- pipeline.py
- numpy
- 4. magnitude.py — ขนาดแผ่นดินไหว
- run_travel_time.py
- make_mmi_map
- 3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว
- run_magnitude.py
- correction_model
- magnitude.py
- eew_system.py
- haversine_km
- build_sites
- plot_mmi_map
- _mmi_on_grid
- README.md

## God Nodes (most connected - your core abstractions)
1. `haversine_km()` - 37 edges
2. `locate_event()` - 23 edges
3. `phase_travel_time()` - 20 edges
4. `detect_p_wave()` - 18 edges
5. `predict_arrival()` - 18 edges
6. `azimuth_deg()` - 18 edges
7. `load_station_txt()` - 15 edges
8. `make_map()` - 14 edges
9. `geiger_locate_2layer()` - 14 edges
10. `pick_p_window()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `3.11 หาความลึกแบบมีเงื่อนไข — `refine_depth`` --references--> `refine_depth()`  [INFERRED]
  EEW_formulas.md → pipeline.py
- `ลำดับการทำงาน (pipeline)` --references--> `plot_mmi_map()`  [INFERRED]
  CLAUDE.md → run_intensity.py
- `ลำดับการทำงาน (pipeline)` --references--> `compute()`  [INFERRED]
  CLAUDE.md → run_intensity.py
- `ลำดับการทำงาน (pipeline)` --references--> `EEWSystem`  [INFERRED]
  CLAUDE.md → eew_system.py
- `ลำดับการทำงาน (pipeline)` --references--> `make_station_mmi_map()`  [INFERRED]
  CLAUDE.md → map_plot.py

## Import Cycles
- None detected.

## Communities (18 total, 1 thin omitted)

### Community 0 - "run_intensity.py"
Cohesion: 0.19
Nodes (17): detail_report(), _epi_html(), lead_text(), main(), make_map(), make_station_map(), method_text(), _mmi_txt() (+9 more)

### Community 1 - "map_plot.py"
Cohesion: 0.07
Nodes (22): _circle_coords(), _great_circle(), _kml_color(), make_multi_station_map(), _plain(), save_kml(), place(), style() (+14 more)

### Community 2 - "intensity.py"
Cohesion: 0.10
Nodes (12): action_text(), alert_level(), distance_to_trace_km(), fault_distance_from_hypo(), ipe_allen2012(), mmi_class(), mmi_from_pgv(), mmi_slope() (+4 more)

### Community 3 - "pipeline.py"
Cohesion: 0.07
Nodes (31): ข้อมูล, find_station_file(), _search_folders(), pick_weight(), predict_arrival(), _as_folder(), associate(), _cfg() (+23 more)

### Community 4 - "numpy"
Cohesion: 0.06
Nodes (32): check_units(), detect_sensor_type(), detect_station_type(), load_station_txt(), _parse_time(), aic_pick(), allen_cf(), _cfg() (+24 more)

### Community 5 - "4. magnitude.py — ขนาดแผ่นดินไหว"
Cohesion: 0.06
Nodes (35): 0. signal_utils.py — ฟังก์ชันพื้นฐาน, 1.1 Characteristic Function ของ Allen (1978), 1.2 STA/LTA, 1.3 กันการ trigger บน noise burst (รถวิ่งผ่าน ประตูปิด ฯลฯ), 1.4 ปรับเวลาให้แม่นด้วย AIC (Maeda, 1985) — 2 รอบ, 1.5 คุณภาพ pick (แบบ Hypoinverse, Klein 2002), 1.6 ทิศการเคลื่อนที่แรก (First motion), 1.7 Pick คลื่น P ในหน้าต่าง (re-pick หลังรู้ตำแหน่งคร่าว ๆ) (+27 more)

### Community 6 - "run_travel_time.py"
Cohesion: 0.09
Nodes (21): make_travel_map(), analyse(), blind_zone_km(), fmt(), magnitude_ready_time(), main(), make_map(), phase_name() (+13 more)

### Community 7 - "make_mmi_map"
Cohesion: 0.17
Nodes (8): _add_rupture(), _finish(), make_mmi_map(), make_station_mmi_map(), _mmi_label(), mmi_level(), _new_map(), _station_table()

### Community 8 - "3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว"
Cohesion: 0.08
Nodes (20): CLAUDE.md — โปรเจ็ค EEW (Earthquake Early Warning) สำหรับประเทศไทย, Graphify, graphify, การรัน, ข้อควรระวังเวลาแก้โค้ด, ค่าตั้งต้น, หลักการออกแบบ, event_dir() (+12 more)

### Community 10 - "run_magnitude.py"
Cohesion: 0.07
Nodes (35): ลำดับการทำงาน (pipeline), resolve_data_path(), make_magnitude_map(), despike(), is_clipped(), observed(), city_lines(), compute() (+27 more)

### Community 11 - "correction_model"
Cohesion: 0.16
Nodes (9): _base(), _candidates(), _correction_fit(), correction_model(), _fit(), _mmi_rings(), model_corr(), _robust_trend() (+1 more)

### Community 12 - "magnitude.py"
Cohesion: 0.06
Nodes (24): broadband_velocity(), _butter_mag(), choose_preferred(), _clip(), _distance_factor(), magnitude_from_pd(), magnitude_from_tauc(), msbb_from_velocity() (+16 more)

### Community 14 - "eew_system.py"
Cohesion: 0.06
Nodes (25): 3.5 Geiger's method บนผิวโลกทรงกลม + โลก 2 ชั้น (`geiger_locate_2layer`), EEWSystem, azimuthal_gap(), geiger_locate_2layer(), tcalc(), observations(), phase_name(), phase_travel_time() (+17 more)

### Community 16 - "haversine_km"
Cohesion: 0.24
Nodes (7): การเตือนและ teleseism, flag_gross_outliers(), location_at(), magnitude_at(), shear_check(), simulate(), haversine_km()

### Community 17 - "build_sites"
Cohesion: 0.17
Nodes (7): build_sites(), compute(), select_rupture(), site_rjb(), station_csv(), station_sensor(), station_vs30()

### Community 21 - "plot_mmi_map"
Cohesion: 0.25
Nodes (4): _halo(), _load_land(), plot_mmi_map(), _usgs_reference()

### Community 22 - "_mmi_on_grid"
Cohesion: 0.25
Nodes (4): mmi_field(), _mmi_on_grid(), _mmi_rgba(), _trace_dist_grid()

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` connect `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` to `4. magnitude.py — ขนาดแผ่นดินไหว`, `eew_system.py`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._
- **Should `map_plot.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06938775510204082 - nodes in this community are weakly interconnected._
- **Why does `สูตรที่ใช้ในระบบ EEW (Earthquake Early Warning) — ฉบับปรับปรุง` connect `4. magnitude.py — ขนาดแผ่นดินไหว` to `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`?**
  _High betweenness centrality (0.120) - this node is a cross-community bridge._
- **Should `intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.10333333333333333 - nodes in this community are weakly interconnected._
- **Why does `geiger_locate_2layer()` connect `eew_system.py` to `haversine_km`, `run_intensity.py`, `pipeline.py`, `numpy`?**
  _High betweenness centrality (0.099) - this node is a cross-community bridge._
- **Should `pipeline.py` be split into smaller, more focused modules?**
  _Cohesion score 0.07256894049346879 - nodes in this community are weakly interconnected._
- **Should `numpy` be split into smaller, more focused modules?**
  _Cohesion score 0.05661005661005661 - nodes in this community are weakly interconnected._