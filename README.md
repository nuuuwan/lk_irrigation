# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_14:15:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,650 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 14:15:13 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | -0.009 |  |
| 2026-12-11 14:12:35 | Galgamuwa (Mee Oya) | 1.85 | 🟢 Normal | -108.000 |  |
| 2026-12-11 14:12:34 | Galgamuwa (Mee Oya) | 1.88 | 🟢 Normal | -108.000 |  |
| 2026-12-11 14:11:13 | Horowpothana (Yan Oya) | 2.77 | 🟢 Normal | -0.027 |  |
| 2026-12-11 14:09:44 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.009 |  |
| 2026-12-11 14:09:31 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:09:13 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:07:22 | Dunamale (Aththanagalu Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:06:52 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:06:13 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:06:03 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:05:59 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:05:22 | Weraganthota (Mahaweli Ganga) | 0.18 | 🟢 Normal | -0.045 |  |
| 2026-12-11 14:04:46 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:04:20 | Giriulla (Maha Oya) | 2.03 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:04:20 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:04:09 | Moragaswewa (Deduru Oya) | 2.46 | 🟢 Normal | -0.519 |  |
| 2026-12-11 14:04:01 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-11 14:03:56 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-11 14:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.020 |  |
| 2026-12-11 14:03:19 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-11 14:03:15 | Hanwella (Kelani Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:03:01 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:02:52 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-11 14:02:41 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:02:38 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.031 |  |
| 2026-12-11 14:02:36 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-11 14:02:31 | Katharagama (Menik Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:02:29 | Moraketiya (Walawe Ganga) | 1.64 | 🟢 Normal | -0.068 |  |
| 2026-12-11 14:02:08 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:01:58 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-11 14:01:55 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:01:37 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:01:36 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:01:23 | Thanthirimale (Malwathu Oya) | 7.14 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 14:01:22 | Manampitiya (Mahaweli Ganga) | 3.87 | 🟡 Alert | -0.060 |  |
| 2026-12-11 14:01:21 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:01:17 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-11 14:00:58 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:00:06 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 14:01:23 | Thanthirimale (Malwathu Oya) | 7.14 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 14:01:22 | Manampitiya (Mahaweli Ganga) | 3.87 | 🟡 Alert | -0.060 |  |
| 2026-12-11 14:01:17 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-11 14:03:56 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-11 14:03:19 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-11 14:02:36 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-11 14:00:58 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:01:37 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:09:13 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:05:59 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:01:36 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:03:15 | Hanwella (Kelani Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:02:41 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:04:20 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:07:22 | Dunamale (Aththanagalu Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:06:13 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:04:46 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:03:01 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:01:55 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-11 14:15:13 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | -0.009 |  |
| 2026-12-11 14:09:44 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.009 |  |
| 2026-12-11 14:04:20 | Giriulla (Maha Oya) | 2.03 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:06:03 | Badalgama (Maha Oya) | 3.22 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:09:31 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:02:31 | Katharagama (Menik Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:06:52 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:02:08 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:01:21 | Thaldena (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-11 14:01:58 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-11 14:02:52 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-11 14:04:01 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-11 14:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.020 |  |
| 2026-12-11 14:00:06 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-11 14:11:13 | Horowpothana (Yan Oya) | 2.77 | 🟢 Normal | -0.027 |  |
| 2026-12-11 14:02:38 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.031 |  |
| 2026-12-11 14:05:22 | Weraganthota (Mahaweli Ganga) | 0.18 | 🟢 Normal | -0.045 |  |
| 2026-12-11 14:02:29 | Moraketiya (Walawe Ganga) | 1.64 | 🟢 Normal | -0.068 |  |
| 2026-12-11 14:04:09 | Moragaswewa (Deduru Oya) | 2.46 | 🟢 Normal | -0.519 |  |
| 2026-12-11 14:12:35 | Galgamuwa (Mee Oya) | 1.85 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)