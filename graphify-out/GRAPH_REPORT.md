# Graph Report - code  (2026-11-10)

## Corpus Check
- 26 files · ~43,208 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 564 nodes · 1300 edges · 24 communities (22 shown, 2 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 27 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `0f64de39`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- make_map
- map_plot.py
- intensity.py
- pipeline.py
- p_wave.py
- 4. magnitude.py — ขนาดแผ่นดินไหว
- run_travel_time.py
- EEWSystem
- 3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว
- s_wave.py
- run_magnitude.py
- correction_model
- magnitude.py
- signal_utils.py
- travel_time.py
- run_intensity.py
- simulate
- build_sites
- data_loader.py
- run_s_wave.py
- remove_offset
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
- `3.5 Geiger's method บนผิวโลกทรงกลม + โลก 2 ชั้น (`geiger_locate_2layer`)` --references--> `geiger_locate_2layer()`  [INFERRED]
  EEW_formulas.md → epicenter.py
- `ข้อมูล` --references--> `check_time_coverage()`  [INFERRED]
  CLAUDE.md → pipeline.py
- `3.10 ตรวจแผ่นดินไหวไกลมาก (teleseism) — `teleseism_check`` --references--> `teleseism_check()`  [INFERRED]
  EEW_formulas.md → pipeline.py
- `3.11 หาความลึกแบบมีเงื่อนไข — `refine_depth`` --references--> `refine_depth()`  [INFERRED]
  EEW_formulas.md → pipeline.py
- `ลำดับการทำงาน (pipeline)` --references--> `EEWSystem`  [INFERRED]
  CLAUDE.md → eew_system.py

## Import Cycles
- None detected.

## Communities (24 total, 2 thin omitted)

### Community 0 - "make_map"
Cohesion: 0.20
Nodes (11): detail_report(), _epi_html(), lead_text(), make_map(), _make_map_leaflet(), make_station_map(), obs_mmi(), _popup_html() (+3 more)

### Community 1 - "map_plot.py"
Cohesion: 0.05
Nodes (31): _add_rupture(), _circle_coords(), _finish(), _great_circle(), _kml_color(), make_magnitude_map(), make_mmi_map(), make_multi_station_map() (+23 more)

### Community 2 - "intensity.py"
Cohesion: 0.13
Nodes (10): action_text(), alert_level(), fault_distance_from_hypo(), ipe_allen2012(), mmi_class(), mmi_slope(), _predict_core(), predict_mmi() (+2 more)

### Community 3 - "pipeline.py"
Cohesion: 0.06
Nodes (43): resolve_data_path(), 3.11 หาความลึกแบบมีเงื่อนไข — `refine_depth`, azimuthal_gap(), geiger_locate_2layer(), tcalc(), observations(), phase_name(), phase_travel_time() (+35 more)

### Community 4 - "p_wave.py"
Cohesion: 0.13
Nodes (12): distance_to_trace_km(), mmi_from_pgv(), allen_cf(), _cfg(), first_motion(), first_real_trigger(), first_sustained(), is_sustained() (+4 more)

### Community 5 - "4. magnitude.py — ขนาดแผ่นดินไหว"
Cohesion: 0.06
Nodes (35): 0. signal_utils.py — ฟังก์ชันพื้นฐาน, 1.1 Characteristic Function ของ Allen (1978), 1.2 STA/LTA, 1.3 กันการ trigger บน noise burst (รถวิ่งผ่าน ประตูปิด ฯลฯ), 1.4 ปรับเวลาให้แม่นด้วย AIC (Maeda, 1985) — 2 รอบ, 1.5 คุณภาพ pick (แบบ Hypoinverse, Klein 2002), 1.6 ทิศการเคลื่อนที่แรก (First motion), 1.7 Pick คลื่น P ในหน้าต่าง (re-pick หลังรู้ตำแหน่งคร่าว ๆ) (+27 more)

### Community 6 - "run_travel_time.py"
Cohesion: 0.09
Nodes (21): make_travel_map(), analyse(), blind_zone_km(), fmt(), magnitude_ready_time(), main(), make_map(), phase_name() (+13 more)

### Community 7 - "EEWSystem"
Cohesion: 0.17
Nodes (4): EEWSystem, main(), make_station_record(), _wavelet()

### Community 8 - "3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว"
Cohesion: 0.08
Nodes (21): CLAUDE.md — โปรเจ็ค EEW (Earthquake Early Warning) สำหรับประเทศไทย, Graphify, graphify, การรัน, ข้อควรระวังเวลาแก้โค้ด, ข้อมูล, ค่าตั้งต้น, หลักการออกแบบ (+13 more)

### Community 9 - "s_wave.py"
Cohesion: 0.21
Nodes (5): aic_pick(), pick_s_window(), rotate_ne_rt(), s_quality(), bandpass()

### Community 10 - "run_magnitude.py"
Cohesion: 0.09
Nodes (30): ลำดับการทำงาน (pipeline), find_station_file(), _search_folders(), city_lines(), compute(), covers(), detail_report(), _epoch() (+22 more)

### Community 11 - "correction_model"
Cohesion: 0.17
Nodes (8): _base(), _candidates(), correction_model(), _fit(), _mmi_rings(), model_corr(), _robust_trend(), site_corr()

### Community 12 - "magnitude.py"
Cohesion: 0.06
Nodes (27): broadband_velocity(), _butter_mag(), choose_preferred(), _clip(), _distance_factor(), magnitude_from_pd(), magnitude_from_tauc(), msbb_from_velocity() (+19 more)

### Community 14 - "travel_time.py"
Cohesion: 0.15
Nodes (10): alert_time_from_picks(), blind_zone_radius(), _delta_from_R(), hypocentral_distance(), lg_arrival_time(), p_arrival_time(), phase_name(), s_arrival_time() (+2 more)

### Community 15 - "run_intensity.py"
Cohesion: 0.32
Nodes (9): compute(), main(), method_text(), _mmi_txt(), plot_alert(), plot_distance(), _plt(), public_report() (+1 more)

### Community 16 - "simulate"
Cohesion: 0.27
Nodes (6): การเตือนและ teleseism, flag_gross_outliers(), location_at(), magnitude_at(), shear_check(), simulate()

### Community 17 - "build_sites"
Cohesion: 0.22
Nodes (5): build_sites(), site_rjb(), station_csv(), station_sensor(), station_vs30()

### Community 18 - "data_loader.py"
Cohesion: 0.26
Nodes (6): check_units(), detect_sensor_type(), detect_station_type(), load_station_txt(), _parse_time(), differentiate()

### Community 19 - "run_s_wave.py"
Cohesion: 0.30
Nodes (5): detect_p_wave(), main(), to_utc(), main(), _pick_s_with_hypo()

### Community 20 - "remove_offset"
Cohesion: 0.25
Nodes (4): despike(), is_clipped(), observed(), remove_offset()

### Community 21 - "plot_mmi_map"
Cohesion: 0.25
Nodes (4): _halo(), _load_land(), plot_mmi_map(), _usgs_reference()

### Community 22 - "_mmi_on_grid"
Cohesion: 0.25
Nodes (4): mmi_field(), _mmi_on_grid(), _mmi_rgba(), _trace_dist_grid()

## Knowledge Gaps
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` connect `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว` to `pipeline.py`, `4. magnitude.py — ขนาดแผ่นดินไหว`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._
- **Should `map_plot.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05413469735720375 - nodes in this community are weakly interconnected._
- **Why does `สูตรที่ใช้ในระบบ EEW (Earthquake Early Warning) — ฉบับปรับปรุง` connect `4. magnitude.py — ขนาดแผ่นดินไหว` to `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`?**
  _High betweenness centrality (0.120) - this node is a cross-community bridge._
- **Should `intensity.py` be split into smaller, more focused modules?**
  _Cohesion score 0.12648221343873517 - nodes in this community are weakly interconnected._
- **Why does `geiger_locate_2layer()` connect `pipeline.py` to `intensity.py`, `p_wave.py`, `EEWSystem`, `3. epicenter.py + pipeline.py — หาจุดศูนย์กลางแผ่นดินไหว`, `run_intensity.py`, `simulate`?**
  _High betweenness centrality (0.099) - this node is a cross-community bridge._
- **Should `pipeline.py` be split into smaller, more focused modules?**
  _Cohesion score 0.05502392344497608 - nodes in this community are weakly interconnected._
- **Should `p_wave.py` be split into smaller, more focused modules?**
  _Cohesion score 0.12535612535612536 - nodes in this community are weakly interconnected._