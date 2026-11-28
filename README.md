# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--28_23:34:50-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,369 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-28 23:34:50 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.006 |  |
| 2026-11-28 23:25:27 | Magura (Kalu Ganga) | 3.93 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-11-28 23:20:57 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:13:58 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-11-28 23:11:10 | Putupaula (Kalu Ganga) | 1.58 | 🟢 Normal | -0.069 |  |
| 2026-11-28 23:09:36 | Urawa (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-11-28 23:09:20 | Thawalama (Gin Ganga) | 2.75 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-11-28 23:09:12 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:08:43 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | -0.021 |  |
| 2026-11-28 23:08:42 | Rathnapura (Kalu Ganga) | 3.88 | 🟢 Normal | 0.485 | 🔺 Rising |
| 2026-11-28 23:08:32 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:46 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:45 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:40 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:06:56 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-11-28 23:06:09 | Panadugama (Nilwala Ganga) | 5.37 | 🟡 Alert | 0.053 | 🔺 Rising |
| 2026-11-28 23:05:50 | Glencourse (Kelani Ganga) | 11.04 | 🟢 Normal | -0.123 |  |
| 2026-11-28 23:05:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | -0.010 |  |
| 2026-11-28 23:05:15 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-28 23:04:53 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:04:12 | Badalgama (Maha Oya) | 3.38 | 🟢 Normal | -0.040 |  |
| 2026-11-28 23:04:12 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:03:16 | Giriulla (Maha Oya) | 2.12 | 🟢 Normal | -0.040 |  |
| 2026-11-28 23:03:07 | Deraniyagala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.548 | 🔺 Rising |
| 2026-11-28 23:02:55 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:02:33 | Dunamale (Aththanagalu Oya) | 3.79 | 🟡 Alert | -0.020 |  |
| 2026-11-28 23:02:29 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:02:27 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:02:09 | Manampitiya (Mahaweli Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:01:30 | Moragaswewa (Deduru Oya) | 1.89 | 🟢 Normal | -0.080 |  |
| 2026-11-28 23:01:17 | Moraketiya (Walawe Ganga) | 3.06 | 🟡 Alert | 0.000 |  |
| 2026-11-28 23:01:15 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | -0.043 |  |
| 2026-11-28 23:01:00 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:00:52 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:00:29 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-28 23:06:09 | Panadugama (Nilwala Ganga) | 5.37 | 🟡 Alert | 0.053 | 🔺 Rising |
| 2026-11-28 23:01:17 | Moraketiya (Walawe Ganga) | 3.06 | 🟡 Alert | 0.000 |  |
| 2026-11-28 23:05:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | -0.010 |  |
| 2026-11-28 23:02:33 | Dunamale (Aththanagalu Oya) | 3.79 | 🟡 Alert | -0.020 |  |
| 2026-11-28 23:03:07 | Deraniyagala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.548 | 🔺 Rising |
| 2026-11-28 23:08:42 | Rathnapura (Kalu Ganga) | 3.88 | 🟢 Normal | 0.485 | 🔺 Rising |
| 2026-11-28 23:09:20 | Thawalama (Gin Ganga) | 2.75 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-11-28 23:06:56 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-11-28 23:07:40 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-11-28 23:09:36 | Urawa (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-11-28 22:00:18 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-28 23:25:27 | Magura (Kalu Ganga) | 3.93 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-11-28 23:05:15 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-28 23:13:58 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-11-28 23:02:27 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:04:12 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:01:00 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:04:53 | Padiyathalawa (Maduru Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:02:29 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:09:12 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:45 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:20:57 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:08:32 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:46 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:34:50 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.006 |  |
| 2026-11-28 23:02:09 | Manampitiya (Mahaweli Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:00:29 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:00:52 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-11-28 23:08:43 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | -0.021 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-28 23:03:16 | Giriulla (Maha Oya) | 2.12 | 🟢 Normal | -0.040 |  |
| 2026-11-28 23:04:12 | Badalgama (Maha Oya) | 3.38 | 🟢 Normal | -0.040 |  |
| 2026-11-28 23:01:15 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | -0.043 |  |
| 2026-11-28 23:11:10 | Putupaula (Kalu Ganga) | 1.58 | 🟢 Normal | -0.069 |  |
| 2026-11-28 23:01:30 | Moragaswewa (Deduru Oya) | 1.89 | 🟢 Normal | -0.080 |  |
| 2026-11-28 23:05:50 | Glencourse (Kelani Ganga) | 11.04 | 🟢 Normal | -0.123 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)