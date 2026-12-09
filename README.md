# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_22:06:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,192 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 22:06:59 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-09 22:06:59 | Katharagama (Menik Ganga) | 1.98 | 🟢 Normal | -0.029 |  |
| 2026-12-09 22:06:33 | Badalgama (Maha Oya) | 4.37 | 🟢 Normal | 0.000 |  |
| 2026-12-09 22:06:21 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.018 |  |
| 2026-12-09 22:06:14 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-09 22:05:44 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-09 22:05:33 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.021 |  |
| 2026-12-09 22:05:00 | Nakkala (Kumbukkan Oya) | 2.68 | 🟢 Normal | -0.115 |  |
| 2026-12-09 22:04:57 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-09 22:04:42 | Panadugama (Nilwala Ganga) | 4.28 | 🟢 Normal | -0.033 |  |
| 2026-12-09 22:04:12 | Holombuwa (Kelani Ganga) | 1.35 | 🟢 Normal | -0.048 |  |
| 2026-12-09 22:03:46 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.040 |  |
| 2026-12-09 22:03:19 | Thaldena (Mahaweli Ganga) | 1.68 | 🟢 Normal | -0.040 |  |
| 2026-12-09 22:03:15 | Giriulla (Maha Oya) | 3.54 | 🟢 Normal | -0.059 |  |
| 2026-12-09 22:02:59 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | -0.092 |  |
| 2026-12-09 22:02:51 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-09 22:02:42 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.061 |  |
| 2026-12-09 22:02:40 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-09 22:02:32 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 22:02:29 | Siyambalanduwa (Heda Oya) | 2.38 | 🟢 Normal | -0.149 |  |
| 2026-12-09 22:02:09 | Hanwella (Kelani Ganga) | 2.50 | 🟢 Normal | -0.052 |  |
| 2026-12-09 22:01:47 | Dunamale (Aththanagalu Oya) | 2.36 | 🟢 Normal | -0.023 |  |
| 2026-12-09 22:01:38 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.169 |  |
| 2026-12-09 22:01:36 | Horowpothana (Yan Oya) | 7.47 | 🟡 Alert | -0.010 |  |
| 2026-12-09 22:01:36 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 22:01:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-09 22:01:19 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 22:00:38 | Moragaswewa (Deduru Oya) | 6.78 | 🟠 Minor Flood | -0.077 |  |
| 2026-12-09 22:00:37 | Nawalapitiya (Mahaweli Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:30:30 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:28:35 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | -0.033 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 22:00:38 | Moragaswewa (Deduru Oya) | 6.78 | 🟠 Minor Flood | -0.077 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 21:06:23 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 22:01:36 | Horowpothana (Yan Oya) | 7.47 | 🟡 Alert | -0.010 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-09 21:05:24 | Rathnapura (Kalu Ganga) | 2.93 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-09 22:06:14 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-09 22:01:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-09 22:02:51 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-09 22:02:32 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 22:01:36 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 22:06:59 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-09 22:00:37 | Nawalapitiya (Mahaweli Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-09 21:30:30 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 22:06:33 | Badalgama (Maha Oya) | 4.37 | 🟢 Normal | 0.000 |  |
| 2026-12-09 22:01:19 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 22:05:44 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | -0.009 |  |
| 2026-12-09 22:02:40 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-09 22:04:57 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-09 22:06:21 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.018 |  |
| 2026-12-09 21:02:06 | Peradeniya (Mahaweli Ganga) | 3.88 | 🟢 Normal | -0.020 |  |
| 2026-12-09 22:05:33 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.021 |  |
| 2026-12-09 22:01:47 | Dunamale (Aththanagalu Oya) | 2.36 | 🟢 Normal | -0.023 |  |
| 2026-12-09 22:06:59 | Katharagama (Menik Ganga) | 1.98 | 🟢 Normal | -0.029 |  |
| 2026-12-09 21:06:56 | Thawalama (Gin Ganga) | 1.82 | 🟢 Normal | -0.031 |  |
| 2026-12-09 21:08:30 | Urawa (Nilwala Ganga) | 0.86 | 🟢 Normal | -0.032 |  |
| 2026-12-09 22:04:42 | Panadugama (Nilwala Ganga) | 4.28 | 🟢 Normal | -0.033 |  |
| 2026-12-09 22:03:19 | Thaldena (Mahaweli Ganga) | 1.68 | 🟢 Normal | -0.040 |  |
| 2026-12-09 22:03:46 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.040 |  |
| 2026-12-09 22:04:12 | Holombuwa (Kelani Ganga) | 1.35 | 🟢 Normal | -0.048 |  |
| 2026-12-09 22:02:09 | Hanwella (Kelani Ganga) | 2.50 | 🟢 Normal | -0.052 |  |
| 2026-12-09 22:03:15 | Giriulla (Maha Oya) | 3.54 | 🟢 Normal | -0.059 |  |
| 2026-12-09 22:02:42 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.061 |  |
| 2026-12-09 22:02:59 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | -0.092 |  |
| 2026-12-09 22:05:00 | Nakkala (Kumbukkan Oya) | 2.68 | 🟢 Normal | -0.115 |  |
| 2026-12-09 22:02:29 | Siyambalanduwa (Heda Oya) | 2.38 | 🟢 Normal | -0.149 |  |
| 2026-12-09 22:01:38 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.169 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)