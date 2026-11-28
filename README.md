# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_03:33:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,503 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Dunamale — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 03:33:37 | Putupaula (Kalu Ganga) | 1.36 | 🟢 Normal | -0.038 |  |
| 2026-11-29 03:32:16 | Pitabeddara (Nilwala Ganga) | 2.06 | 🟢 Normal | -144.000 |  |
| 2026-11-29 03:32:15 | Pitabeddara (Nilwala Ganga) | 2.10 | 🟢 Normal | -144.000 |  |
| 2026-11-29 03:32:14 | Pitabeddara (Nilwala Ganga) | 2.10 | 🟢 Normal | -144.000 |  |
| 2026-11-29 03:31:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | -0.720 |  |
| 2026-11-29 03:30:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | -0.720 |  |
| 2026-11-29 03:24:54 | Thawalama (Gin Ganga) | 2.84 | 🟢 Normal | -0.233 |  |
| 2026-11-29 03:24:40 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-11-29 03:14:46 | Nagalagam Street (Kelani Ganga) | 0.88 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-11-29 03:12:53 | Magura (Kalu Ganga) | 3.85 | 🟢 Normal | -0.027 |  |
| 2026-11-29 03:07:04 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | -0.009 |  |
| 2026-11-29 03:06:53 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.385 |  |
| 2026-11-29 03:06:51 | Thawalama (Gin Ganga) | 2.91 | 🟢 Normal | -0.233 |  |
| 2026-11-29 03:06:44 | Holombuwa (Kelani Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:06:17 | Thawalama (Gin Ganga) | 2.89 | 🟢 Normal | -0.233 |  |
| 2026-11-29 03:06:15 | Manampitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.028 |  |
| 2026-11-29 03:06:07 | Deraniyagala (Kelani Ganga) | 1.21 | 🟢 Normal | -0.116 |  |
| 2026-11-29 03:04:56 | Rathnapura (Kalu Ganga) | 4.51 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-11-29 03:04:49 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.030 |  |
| 2026-11-29 03:04:49 | Hanwella (Kelani Ganga) | 2.92 | 🟢 Normal | -0.010 |  |
| 2026-11-29 03:04:14 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:03:46 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.385 |  |
| 2026-11-29 03:03:33 | Glencourse (Kelani Ganga) | 11.22 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-11-29 03:03:18 | Baddegama (Gin Ganga) | 2.56 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-11-29 03:03:15 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.024 |  |
| 2026-11-29 03:03:02 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:02:48 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:02:33 | Giriulla (Maha Oya) | 1.97 | 🟢 Normal | -0.031 |  |
| 2026-11-29 03:02:18 | Ellagawa (Kalu Ganga) | 6.38 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-29 03:02:15 | Kuda Oya (Kirindi Oya) | 2.09 | 🟢 Normal | -0.020 |  |
| 2026-11-29 03:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:01:57 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:01:36 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-11-29 03:01:25 | Moragaswewa (Deduru Oya) | 1.59 | 🟢 Normal | -0.051 |  |
| 2026-11-29 03:00:51 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.020 |  |
| 2026-11-29 03:00:43 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:00:19 | Wellawaya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 02:12:49 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-11-29 02:31:49 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.000 |  |
| 2026-11-29 02:05:31 | Dunamale (Aththanagalu Oya) | 3.70 | 🟡 Alert | -0.019 |  |
| 2026-11-29 03:31:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | -0.720 |  |
| 2026-11-29 03:03:33 | Glencourse (Kelani Ganga) | 11.22 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-11-29 03:04:56 | Rathnapura (Kalu Ganga) | 4.51 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-11-29 03:03:18 | Baddegama (Gin Ganga) | 2.56 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-11-29 03:02:18 | Ellagawa (Kalu Ganga) | 6.38 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-29 03:14:46 | Nagalagam Street (Kelani Ganga) | 0.88 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-11-29 03:00:19 | Wellawaya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 03:24:40 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-11-29 03:02:48 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:00:43 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:01:57 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:04:14 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:03:02 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:06:44 | Holombuwa (Kelani Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-11-29 03:07:04 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | -0.009 |  |
| 2026-11-29 01:05:17 | Thanamalwila (Kirindi Oya) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-11-29 03:01:36 | Thaldena (Mahaweli Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-11-29 03:04:49 | Hanwella (Kelani Ganga) | 2.92 | 🟢 Normal | -0.010 |  |
| 2026-11-29 03:02:15 | Kuda Oya (Kirindi Oya) | 2.09 | 🟢 Normal | -0.020 |  |
| 2026-11-29 03:00:51 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.020 |  |
| 2026-11-29 03:03:15 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.024 |  |
| 2026-11-29 03:12:53 | Magura (Kalu Ganga) | 3.85 | 🟢 Normal | -0.027 |  |
| 2026-11-29 03:06:15 | Manampitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.028 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-29 03:04:49 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.030 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 03:02:33 | Giriulla (Maha Oya) | 1.97 | 🟢 Normal | -0.031 |  |
| 2026-11-29 03:33:37 | Putupaula (Kalu Ganga) | 1.36 | 🟢 Normal | -0.038 |  |
| 2026-11-29 03:01:25 | Moragaswewa (Deduru Oya) | 1.59 | 🟢 Normal | -0.051 |  |
| 2026-11-29 03:06:07 | Deraniyagala (Kelani Ganga) | 1.21 | 🟢 Normal | -0.116 |  |
| 2026-11-29 03:24:54 | Thawalama (Gin Ganga) | 2.84 | 🟢 Normal | -0.233 |  |
| 2026-11-29 03:06:53 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.385 |  |
| 2026-11-29 03:32:16 | Pitabeddara (Nilwala Ganga) | 2.06 | 🟢 Normal | -144.000 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)