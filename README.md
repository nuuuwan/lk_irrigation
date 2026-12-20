# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_03:02:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,182 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 03:02:08 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | -0.025 |  |
| 2026-12-21 03:01:58 | Nakkala (Kumbukkan Oya) | 1.21 | 🟢 Normal | -0.023 |  |
| 2026-12-21 03:01:41 | Pitabeddara (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:40 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:36 | Dunamale (Aththanagalu Oya) | 1.09 | 🟢 Normal | -0.015 |  |
| 2026-12-21 03:01:29 | Holombuwa (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:26 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:14 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | -0.006 |  |
| 2026-12-21 03:01:11 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-21 03:01:07 | Magura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:00:43 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-21 03:00:42 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:00:05 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | -0.026 |  |
| 2026-12-21 02:45:10 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.006 |  |
| 2026-12-21 02:36:24 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | -0.023 |  |
| 2026-12-21 02:34:10 | Hanwella (Kelani Ganga) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-21 02:20:16 | Dunamale (Aththanagalu Oya) | 1.10 | 🟢 Normal | -0.015 |  |
| 2026-12-21 02:19:29 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.047 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 02:03:41 | Glencourse (Kelani Ganga) | 9.43 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-21 02:00:57 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-21 02:05:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 03:00:42 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:26 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:06:08 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:07 | Magura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:41 | Pitabeddara (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 02:03:07 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 01:01:21 | Ellagawa (Kalu Ganga) | 4.68 | 🟢 Normal | 0.000 |  |
| 2026-12-21 00:07:46 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:40 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-21 02:03:11 | Badalgama (Maha Oya) | 2.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:29 | Holombuwa (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:11 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-21 02:01:57 | Thanamalwila (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-21 03:01:14 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | -0.006 |  |
| 2026-12-21 02:13:38 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.006 |  |
| 2026-12-21 02:45:10 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.006 |  |
| 2026-12-21 01:17:22 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.008 |  |
| 2026-12-21 02:04:24 | Giriulla (Maha Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-21 03:00:43 | Thaldena (Mahaweli Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-21 03:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-21 03:01:36 | Dunamale (Aththanagalu Oya) | 1.09 | 🟢 Normal | -0.015 |  |
| 2026-12-21 02:05:20 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.019 |  |
| 2026-12-21 02:04:36 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-21 02:34:10 | Hanwella (Kelani Ganga) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-20 18:02:09 | Thanthirimale (Malwathu Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-21 02:01:54 | Manampitiya (Mahaweli Ganga) | 2.44 | 🟢 Normal | -0.021 |  |
| 2026-12-21 03:01:58 | Nakkala (Kumbukkan Oya) | 1.21 | 🟢 Normal | -0.023 |  |
| 2026-12-21 01:19:17 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.024 |  |
| 2026-12-21 03:02:08 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | -0.025 |  |
| 2026-12-21 03:00:05 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | -0.026 |  |
| 2026-12-21 02:05:42 | Panadugama (Nilwala Ganga) | 3.51 | 🟢 Normal | -0.027 |  |
| 2026-12-21 02:02:30 | Peradeniya (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.029 |  |
| 2026-12-21 02:03:07 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2026-12-20 18:02:10 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-21 02:19:29 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.047 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)