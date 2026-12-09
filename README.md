# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_23:19:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,232 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 23:19:35 | Nakkala (Kumbukkan Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:14:14 | Panadugama (Nilwala Ganga) | 4.26 | 🟢 Normal | -0.017 |  |
| 2026-12-09 23:10:38 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:09:08 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-09 23:07:41 | Nakkala (Kumbukkan Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:07:14 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 23:05:44 | Magura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.015 |  |
| 2026-12-09 23:05:22 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-09 23:05:18 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:05:00 | Thaldena (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.049 |  |
| 2026-12-09 23:04:43 | Badalgama (Maha Oya) | 4.36 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:04:33 | Rathnapura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.088 |  |
| 2026-12-09 23:04:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-09 23:04:23 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.040 |  |
| 2026-12-09 23:04:11 | Holombuwa (Kelani Ganga) | 1.31 | 🟢 Normal | -0.040 |  |
| 2026-12-09 23:03:35 | Horowpothana (Yan Oya) | 7.46 | 🟡 Alert | -0.010 |  |
| 2026-12-09 23:03:33 | Peradeniya (Mahaweli Ganga) | 3.78 | 🟢 Normal | -0.091 |  |
| 2026-12-09 23:03:23 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:03:16 | Dunamale (Aththanagalu Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:03:08 | Giriulla (Maha Oya) | 3.48 | 🟢 Normal | -0.060 |  |
| 2026-12-09 23:02:57 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | -0.199 |  |
| 2026-12-09 23:02:37 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-09 23:02:30 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:02:10 | Moraketiya (Walawe Ganga) | 2.69 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-09 23:02:10 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.040 |  |
| 2026-12-09 23:02:09 | Siyambalanduwa (Heda Oya) | 2.30 | 🟢 Normal | -0.080 |  |
| 2026-12-09 23:01:47 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:01:28 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 23:01:24 | Moragaswewa (Deduru Oya) | 6.73 | 🟠 Minor Flood | -0.049 |  |
| 2026-12-09 23:01:21 | Pitabeddara (Nilwala Ganga) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-09 23:01:06 | Ellagawa (Kalu Ganga) | 5.64 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 23:00:44 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:00:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.47 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-09 23:00:23 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 23:01:24 | Moragaswewa (Deduru Oya) | 6.73 | 🟠 Minor Flood | -0.049 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 23:07:14 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 23:03:35 | Horowpothana (Yan Oya) | 7.46 | 🟡 Alert | -0.010 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-09 23:02:10 | Moraketiya (Walawe Ganga) | 2.69 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-09 23:09:08 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-09 23:02:37 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-09 23:01:28 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 23:00:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.47 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-09 23:01:06 | Ellagawa (Kalu Ganga) | 5.64 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 23:19:35 | Nakkala (Kumbukkan Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:01:47 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:05:18 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:00:23 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:03:23 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 23:10:38 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:03:16 | Dunamale (Aththanagalu Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:00:44 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:02:30 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:04:43 | Badalgama (Maha Oya) | 4.36 | 🟢 Normal | -0.010 |  |
| 2026-12-09 23:04:25 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-09 23:01:21 | Pitabeddara (Nilwala Ganga) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-09 23:05:44 | Magura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.015 |  |
| 2026-12-09 23:14:14 | Panadugama (Nilwala Ganga) | 4.26 | 🟢 Normal | -0.017 |  |
| 2026-12-09 22:06:21 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.018 |  |
| 2026-12-09 23:05:22 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-09 22:06:59 | Katharagama (Menik Ganga) | 1.98 | 🟢 Normal | -0.029 |  |
| 2026-12-09 23:04:23 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.040 |  |
| 2026-12-09 23:02:10 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.040 |  |
| 2026-12-09 23:04:11 | Holombuwa (Kelani Ganga) | 1.31 | 🟢 Normal | -0.040 |  |
| 2026-12-09 23:05:00 | Thaldena (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.049 |  |
| 2026-12-09 23:03:08 | Giriulla (Maha Oya) | 3.48 | 🟢 Normal | -0.060 |  |
| 2026-12-09 23:02:09 | Siyambalanduwa (Heda Oya) | 2.30 | 🟢 Normal | -0.080 |  |
| 2026-12-09 23:04:33 | Rathnapura (Kalu Ganga) | 2.80 | 🟢 Normal | -0.088 |  |
| 2026-12-09 23:03:33 | Peradeniya (Mahaweli Ganga) | 3.78 | 🟢 Normal | -0.091 |  |
| 2026-12-09 23:02:57 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | -0.199 |  |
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

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)