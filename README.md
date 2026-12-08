# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_23:16:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,335 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Padiyathalawa — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 23:16:52 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-08 23:08:57 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:08:10 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | -0.010 |  |
| 2026-12-08 23:07:57 | Padiyathalawa (Maduru Oya) | 4.50 | 🟠 Minor Flood | 1.143 | 🔺 Rising |
| 2026-12-08 23:07:27 | Holombuwa (Kelani Ganga) | 2.09 | 🟢 Normal | -0.163 |  |
| 2026-12-08 23:07:07 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 23:06:33 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:06:07 | Wellawaya (Kirindi Oya) | 1.76 | 🟢 Normal | 0.719 | 🔺 Rising |
| 2026-12-08 23:05:42 | Rathnapura (Kalu Ganga) | 2.04 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-08 23:05:39 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:05:29 | Dunamale (Aththanagalu Oya) | 2.50 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-08 23:05:24 | Badalgama (Maha Oya) | 4.07 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-08 23:04:39 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:04:36 | Peradeniya (Mahaweli Ganga) | 5.14 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-08 23:04:35 | Ellagawa (Kalu Ganga) | 5.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 23:04:23 | Nakkala (Kumbukkan Oya) | 3.41 | 🟢 Normal | -0.632 |  |
| 2026-12-08 23:04:16 | Giriulla (Maha Oya) | 3.95 | 🟢 Normal | 0.369 | 🔺 Rising |
| 2026-12-08 23:04:02 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 23:03:59 | Deraniyagala (Kelani Ganga) | 1.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-08 23:03:54 | Horowpothana (Yan Oya) | 7.16 | 🟡 Alert | 0.000 |  |
| 2026-12-08 23:03:38 | Kithulgala (Kelani Ganga) | 1.96 | 🟢 Normal | -0.059 |  |
| 2026-12-08 23:02:49 | Thaldena (Mahaweli Ganga) | 2.19 | 🟢 Normal | -0.304 |  |
| 2026-12-08 23:02:47 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-08 23:02:37 | Thanamalwila (Kirindi Oya) | 1.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 23:02:36 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-08 23:02:28 | Norwood (Kelani Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-08 23:02:11 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:01:49 | Nawalapitiya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-08 23:01:32 | Moragaswewa (Deduru Oya) | 6.95 | 🟠 Minor Flood | 0.083 | 🔺 Rising |
| 2026-12-08 23:01:14 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 23:00:54 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:00:19 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 23:07:57 | Padiyathalawa (Maduru Oya) | 4.50 | 🟠 Minor Flood | 1.143 | 🔺 Rising |
| 2026-12-08 23:01:32 | Moragaswewa (Deduru Oya) | 6.95 | 🟠 Minor Flood | 0.083 | 🔺 Rising |
| 2026-12-08 22:00:36 | Manampitiya (Mahaweli Ganga) | 5.43 | 🟠 Minor Flood | 0.011 | 🔺 Rising |
| 2026-12-08 21:04:35 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-08 23:04:36 | Peradeniya (Mahaweli Ganga) | 5.14 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-08 23:03:54 | Horowpothana (Yan Oya) | 7.16 | 🟡 Alert | 0.000 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-08 23:06:07 | Wellawaya (Kirindi Oya) | 1.76 | 🟢 Normal | 0.719 | 🔺 Rising |
| 2026-12-08 23:04:16 | Giriulla (Maha Oya) | 3.95 | 🟢 Normal | 0.369 | 🔺 Rising |
| 2026-12-08 23:02:47 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-08 23:02:36 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-08 23:05:29 | Dunamale (Aththanagalu Oya) | 2.50 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-08 23:05:24 | Badalgama (Maha Oya) | 4.07 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 23:05:42 | Rathnapura (Kalu Ganga) | 2.04 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-08 23:07:07 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 23:16:52 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-08 23:03:59 | Deraniyagala (Kelani Ganga) | 1.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-08 23:01:14 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 23:02:37 | Thanamalwila (Kirindi Oya) | 1.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 23:04:02 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 23:04:35 | Ellagawa (Kalu Ganga) | 5.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 23:02:11 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:05:39 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:00:54 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:06:33 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:00:19 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:08:57 | Katharagama (Menik Ganga) | 1.87 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:04:39 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-08 23:08:10 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | -0.010 |  |
| 2026-12-08 23:01:49 | Nawalapitiya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-08 23:02:28 | Norwood (Kelani Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-08 21:01:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.034 |  |
| 2026-12-08 23:03:38 | Kithulgala (Kelani Ganga) | 1.96 | 🟢 Normal | -0.059 |  |
| 2026-12-08 23:07:27 | Holombuwa (Kelani Ganga) | 2.09 | 🟢 Normal | -0.163 |  |
| 2026-12-08 22:02:10 | Siyambalanduwa (Heda Oya) | 2.97 | 🟢 Normal | -0.173 |  |
| 2026-12-08 23:02:49 | Thaldena (Mahaweli Ganga) | 2.19 | 🟢 Normal | -0.304 |  |
| 2026-12-08 23:04:23 | Nakkala (Kumbukkan Oya) | 3.41 | 🟢 Normal | -0.632 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)