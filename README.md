# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_04:03:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,853 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 04:03:10 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.346 |  |
| 2026-12-15 04:02:49 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-15 04:02:34 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-15 04:02:31 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 04:02:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:18 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:16 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | -0.162 |  |
| 2026-12-15 04:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 04:02:08 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:07 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 04:01:57 | Glencourse (Kelani Ganga) | 12.77 | 🟢 Normal | 0.223 | 🔺 Rising |
| 2026-12-15 04:01:17 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.031 |  |
| 2026-12-15 03:41:47 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.071 |  |
| 2026-12-15 03:26:48 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-15 03:26:35 | Rathnapura (Kalu Ganga) | 4.00 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 03:24:56 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.071 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 03:04:45 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | -0.020 |  |
| 2026-12-15 03:09:29 | Urawa (Nilwala Ganga) | 3.62 | 🟡 Alert | -0.385 |  |
| 2026-12-15 03:03:14 | Giriulla (Maha Oya) | 3.48 | 🟢 Normal | 0.968 | 🔺 Rising |
| 2026-12-15 03:16:50 | Panadugama (Nilwala Ganga) | 4.61 | 🟢 Normal | 0.642 | 🔺 Rising |
| 2026-12-15 03:08:38 | Thanamalwila (Kirindi Oya) | 2.41 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-15 04:02:34 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-15 04:01:57 | Glencourse (Kelani Ganga) | 12.77 | 🟢 Normal | 0.223 | 🔺 Rising |
| 2026-12-15 03:26:35 | Rathnapura (Kalu Ganga) | 4.00 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 03:05:33 | Hanwella (Kelani Ganga) | 2.60 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-15 03:09:57 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-15 03:19:08 | Pitabeddara (Nilwala Ganga) | 3.68 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 04:02:07 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 03:04:56 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-15 03:21:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 04:02:49 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-15 04:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 03:05:05 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 03:19:26 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-15 03:00:44 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 04:02:31 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 04:02:18 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:08 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 04:02:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:04:33 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:11:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:13:19 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:00:08 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:00:33 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-15 03:01:58 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-15 04:01:17 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.031 |  |
| 2026-12-15 03:03:39 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.031 |  |
| 2026-12-15 03:41:47 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.071 |  |
| 2026-12-15 04:02:16 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | -0.162 |  |
| 2026-12-15 03:07:57 | Holombuwa (Kelani Ganga) | 1.57 | 🟢 Normal | -0.199 |  |
| 2026-12-15 03:09:46 | Deraniyagala (Kelani Ganga) | 2.21 | 🟢 Normal | -0.205 |  |
| 2026-12-15 04:03:10 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.346 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)