# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_06:13:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,586 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 06:13:09 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-09 06:11:55 | Holombuwa (Kelani Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-09 06:10:51 | Weraganthota (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.024 |  |
| 2026-12-09 06:10:08 | Padiyathalawa (Maduru Oya) | 3.60 | 🟢 Normal | 180.000 | 🔺 Rising |
| 2026-12-09 06:10:06 | Padiyathalawa (Maduru Oya) | 3.50 | 🟢 Normal | 180.000 | 🔺 Rising |
| 2026-12-09 06:08:42 | Panadugama (Nilwala Ganga) | 4.78 | 🟢 Normal | -0.046 |  |
| 2026-12-09 06:08:29 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 06:07:06 | Norwood (Kelani Ganga) | 1.03 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-09 06:06:57 | Peradeniya (Mahaweli Ganga) | 4.29 | 🟢 Normal | -0.269 |  |
| 2026-12-09 06:06:38 | Katharagama (Menik Ganga) | 1.75 | 🟢 Normal | -0.047 |  |
| 2026-12-09 06:06:31 | Pitabeddara (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.021 |  |
| 2026-12-09 06:06:25 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:05:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-09 06:05:50 | Badalgama (Maha Oya) | 4.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 06:05:15 | Thaldena (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.196 |  |
| 2026-12-09 06:05:07 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | -0.030 |  |
| 2026-12-09 06:05:02 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-09 06:04:41 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:04:31 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-09 06:04:19 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:03:59 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-09 06:03:39 | Moragaswewa (Deduru Oya) | 7.80 | 🔴 Major Flood | 0.289 | 🔺 Rising |
| 2026-12-09 06:03:37 | Giriulla (Maha Oya) | 3.93 | 🟢 Normal | -0.095 |  |
| 2026-12-09 06:03:18 | Manampitiya (Mahaweli Ganga) | 5.49 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 06:03:18 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:02:57 | Glencourse (Kelani Ganga) | 11.31 | 🟢 Normal | -0.039 |  |
| 2026-12-09 06:02:54 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.023 |  |
| 2026-12-09 06:02:52 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:02:46 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.022 |  |
| 2026-12-09 06:02:32 | Kuda Oya (Kirindi Oya) | 2.09 | 🟢 Normal | -0.141 |  |
| 2026-12-09 06:02:17 | Dunamale (Aththanagalu Oya) | 2.72 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:01:57 | Nakkala (Kumbukkan Oya) | 3.68 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-09 06:01:49 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.043 |  |
| 2026-12-09 06:01:43 | Horowpothana (Yan Oya) | 7.20 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 06:01:43 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.108 |  |
| 2026-12-09 06:01:38 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-09 06:01:32 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-09 06:01:09 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:00:42 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-09 05:36:55 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | -0.141 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 06:03:39 | Moragaswewa (Deduru Oya) | 7.80 | 🔴 Major Flood | 0.289 | 🔺 Rising |
| 2026-12-09 06:03:18 | Manampitiya (Mahaweli Ganga) | 5.49 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 06:13:09 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-09 06:01:43 | Horowpothana (Yan Oya) | 7.20 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 06:10:08 | Padiyathalawa (Maduru Oya) | 3.60 | 🟢 Normal | 180.000 | 🔺 Rising |
| 2026-12-09 06:01:57 | Nakkala (Kumbukkan Oya) | 3.68 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-09 06:05:02 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 06:01:38 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-09 06:08:29 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 06:01:32 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-09 06:05:50 | Badalgama (Maha Oya) | 4.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 06:05:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.95 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-09 06:07:06 | Norwood (Kelani Ganga) | 1.03 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-09 06:01:09 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:04:41 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:04:19 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:02:17 | Dunamale (Aththanagalu Oya) | 2.72 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:03:18 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:06:25 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:03:59 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-09 06:11:55 | Holombuwa (Kelani Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-09 06:06:31 | Pitabeddara (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.021 |  |
| 2026-12-09 06:02:46 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.022 |  |
| 2026-12-09 06:02:54 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.023 |  |
| 2026-12-09 06:10:51 | Weraganthota (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.024 |  |
| 2026-12-09 06:04:31 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-09 06:05:07 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | -0.030 |  |
| 2026-12-09 06:02:57 | Glencourse (Kelani Ganga) | 11.31 | 🟢 Normal | -0.039 |  |
| 2026-12-09 06:00:42 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-09 06:01:49 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.043 |  |
| 2026-12-09 06:08:42 | Panadugama (Nilwala Ganga) | 4.78 | 🟢 Normal | -0.046 |  |
| 2026-12-09 06:06:38 | Katharagama (Menik Ganga) | 1.75 | 🟢 Normal | -0.047 |  |
| 2026-12-09 06:03:37 | Giriulla (Maha Oya) | 3.93 | 🟢 Normal | -0.095 |  |
| 2026-12-09 06:01:43 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.108 |  |
| 2026-12-09 06:02:32 | Kuda Oya (Kirindi Oya) | 2.09 | 🟢 Normal | -0.141 |  |
| 2026-12-09 06:05:15 | Thaldena (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.196 |  |
| 2026-12-09 06:06:57 | Peradeniya (Mahaweli Ganga) | 4.29 | 🟢 Normal | -0.269 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)