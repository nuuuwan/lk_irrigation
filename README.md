# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_22:14:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,809 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Thawalama — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 22:14:23 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:10:59 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:09:32 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-03 22:08:04 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-03 22:07:31 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.000 |  |
| 2026-12-03 22:06:50 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-03 22:06:06 | Thawalama (Gin Ganga) | 4.87 | 🟡 Alert | 0.067 | 🔺 Rising |
| 2026-12-03 22:05:59 | Rathnapura (Kalu Ganga) | 2.27 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-03 22:05:21 | Pitabeddara (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.484 | 🔺 Rising |
| 2026-12-03 22:05:17 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:05:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.96 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 22:04:56 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.010 |  |
| 2026-12-03 22:04:50 | Magura (Kalu Ganga) | 4.48 | 🟡 Alert | 0.349 | 🔺 Rising |
| 2026-12-03 22:04:41 | Peradeniya (Mahaweli Ganga) | 2.75 | 🟢 Normal | -0.010 |  |
| 2026-12-03 22:04:21 | Baddegama (Gin Ganga) | 2.54 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-03 22:04:12 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.167 |  |
| 2026-12-03 22:04:06 | Moraketiya (Walawe Ganga) | 1.40 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-03 22:04:01 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-03 22:03:33 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.021 |  |
| 2026-12-03 22:03:16 | Norwood (Kelani Ganga) | 0.00 | 🟢 Normal | -0.850 |  |
| 2026-12-03 22:03:12 | Nakkala (Kumbukkan Oya) | 2.96 | 🟢 Normal | 0.282 | 🔺 Rising |
| 2026-12-03 22:03:01 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-03 22:02:58 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.417 |  |
| 2026-12-03 22:02:57 | Manampitiya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-03 22:02:44 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | -0.021 |  |
| 2026-12-03 22:02:40 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-03 22:02:20 | Glencourse (Kelani Ganga) | 11.20 | 🟢 Normal | -0.080 |  |
| 2026-12-03 22:02:09 | Deraniyagala (Kelani Ganga) | 0.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-03 22:02:06 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:01:40 | Siyambalanduwa (Heda Oya) | 1.71 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 22:01:39 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | 0.187 | 🔺 Rising |
| 2026-12-03 22:01:22 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-03 22:01:19 | Yaka Wewa (Ma Oya) | 0.98 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-03 22:01:11 | Ellagawa (Kalu Ganga) | 5.77 | 🟢 Normal | -0.041 |  |
| 2026-12-03 22:00:34 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.063 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 22:04:50 | Magura (Kalu Ganga) | 4.48 | 🟡 Alert | 0.349 | 🔺 Rising |
| 2026-12-03 22:06:06 | Thawalama (Gin Ganga) | 4.87 | 🟡 Alert | 0.067 | 🔺 Rising |
| 2026-12-03 22:07:31 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | 0.000 |  |
| 2026-12-03 22:01:22 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-03 22:05:21 | Pitabeddara (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.484 | 🔺 Rising |
| 2026-12-03 22:03:12 | Nakkala (Kumbukkan Oya) | 2.96 | 🟢 Normal | 0.282 | 🔺 Rising |
| 2026-12-03 22:04:06 | Moraketiya (Walawe Ganga) | 1.40 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-03 22:01:39 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | 0.187 | 🔺 Rising |
| 2026-12-03 22:05:59 | Rathnapura (Kalu Ganga) | 2.27 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-03 22:02:57 | Manampitiya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-03 22:04:01 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-03 22:03:01 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-03 22:09:32 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-03 22:04:21 | Baddegama (Gin Ganga) | 2.54 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-03 22:00:34 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-03 22:01:19 | Yaka Wewa (Ma Oya) | 0.98 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-03 22:02:40 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-03 22:06:50 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-03 22:02:09 | Deraniyagala (Kelani Ganga) | 0.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-03 22:01:40 | Siyambalanduwa (Heda Oya) | 1.71 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 22:05:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.96 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:10:59 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:02:06 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:14:23 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:05:17 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-03 22:04:41 | Peradeniya (Mahaweli Ganga) | 2.75 | 🟢 Normal | -0.010 |  |
| 2026-12-03 22:04:56 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.010 |  |
| 2026-12-03 22:08:04 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-03 22:03:33 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.021 |  |
| 2026-12-03 22:02:44 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | -0.021 |  |
| 2026-12-03 22:01:11 | Ellagawa (Kalu Ganga) | 5.77 | 🟢 Normal | -0.041 |  |
| 2026-12-03 21:03:04 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | -0.063 |  |
| 2026-12-03 22:02:20 | Glencourse (Kelani Ganga) | 11.20 | 🟢 Normal | -0.080 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-03 22:04:12 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.167 |  |
| 2026-12-03 22:02:58 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.417 |  |
| 2026-12-03 22:03:16 | Norwood (Kelani Ganga) | 0.00 | 🟢 Normal | -0.850 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)