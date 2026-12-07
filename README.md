# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_20:23:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,334 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 20:23:45 | Panadugama (Nilwala Ganga) | 5.68 | 🟡 Alert | -0.019 |  |
| 2026-12-07 20:15:18 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 20:13:44 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-07 20:12:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.12 | 🟢 Normal | -0.033 |  |
| 2026-12-07 20:09:02 | Holombuwa (Kelani Ganga) | 2.05 | 🟢 Normal | -0.150 |  |
| 2026-12-07 20:08:46 | Peradeniya (Mahaweli Ganga) | 3.90 | 🟢 Normal | -0.185 |  |
| 2026-12-07 20:08:45 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-07 20:08:12 | Horowpothana (Yan Oya) | 6.42 | 🟡 Alert | 0.064 | 🔺 Rising |
| 2026-12-07 20:07:10 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 20:06:28 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:06:22 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 20:06:22 | Badalgama (Maha Oya) | 4.34 | 🟢 Normal | 0.223 | 🔺 Rising |
| 2026-12-07 20:06:17 | Kithulgala (Kelani Ganga) | 2.00 | 🟢 Normal | -0.104 |  |
| 2026-12-07 20:06:01 | Giriulla (Maha Oya) | 4.45 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-07 20:05:59 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:05:19 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.035 |  |
| 2026-12-07 20:05:10 | Magura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:05:03 | Baddegama (Gin Ganga) | 2.49 | 🟢 Normal | -0.021 |  |
| 2026-12-07 20:04:46 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-07 20:04:39 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:04:33 | Deraniyagala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.152 |  |
| 2026-12-07 20:04:06 | Ellagawa (Kalu Ganga) | 5.64 | 🟢 Normal | -0.032 |  |
| 2026-12-07 20:03:36 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:03:36 | Siyambalanduwa (Heda Oya) | 2.74 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-07 20:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:03:12 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:02:58 | Nakkala (Kumbukkan Oya) | 3.05 | 🟢 Normal | -0.116 |  |
| 2026-12-07 20:02:17 | Hanwella (Kelani Ganga) | 2.81 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-07 20:02:13 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:02:08 | Moraketiya (Walawe Ganga) | 2.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 20:02:06 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.595 | 🔺 Rising |
| 2026-12-07 20:01:57 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | 0.021 | 🔺 Rising |
| 2026-12-07 20:01:22 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-07 20:01:17 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 20:01:17 | Glencourse (Kelani Ganga) | 11.56 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-07 20:00:44 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 19:59:53 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 20:01:57 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | 0.021 | 🔺 Rising |
| 2026-12-07 20:15:18 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 20:08:12 | Horowpothana (Yan Oya) | 6.42 | 🟡 Alert | 0.064 | 🔺 Rising |
| 2026-12-07 20:23:45 | Panadugama (Nilwala Ganga) | 5.68 | 🟡 Alert | -0.019 |  |
| 2026-12-07 20:02:06 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.595 | 🔺 Rising |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 20:06:22 | Badalgama (Maha Oya) | 4.34 | 🟢 Normal | 0.223 | 🔺 Rising |
| 2026-12-07 20:02:17 | Hanwella (Kelani Ganga) | 2.81 | 🟢 Normal | 0.111 | 🔺 Rising |
| 2026-12-07 20:03:36 | Siyambalanduwa (Heda Oya) | 2.74 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-07 20:01:17 | Glencourse (Kelani Ganga) | 11.56 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-07 20:13:44 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-07 20:06:01 | Giriulla (Maha Oya) | 4.45 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-07 20:01:22 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-07 20:04:46 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 20:00:44 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 20:08:45 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-07 20:06:22 | Thaldena (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-07 20:01:17 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 20:02:08 | Moraketiya (Walawe Ganga) | 2.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 20:07:10 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 20:03:36 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:04:39 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:05:59 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:03:12 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 20:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:05:10 | Magura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:02:13 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-07 20:06:28 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 20:05:03 | Baddegama (Gin Ganga) | 2.49 | 🟢 Normal | -0.021 |  |
| 2026-12-07 20:04:06 | Ellagawa (Kalu Ganga) | 5.64 | 🟢 Normal | -0.032 |  |
| 2026-12-07 20:12:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.12 | 🟢 Normal | -0.033 |  |
| 2026-12-07 20:05:19 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.035 |  |
| 2026-12-07 20:06:17 | Kithulgala (Kelani Ganga) | 2.00 | 🟢 Normal | -0.104 |  |
| 2026-12-07 20:02:58 | Nakkala (Kumbukkan Oya) | 3.05 | 🟢 Normal | -0.116 |  |
| 2026-12-07 20:09:02 | Holombuwa (Kelani Ganga) | 2.05 | 🟢 Normal | -0.150 |  |
| 2026-12-07 20:04:33 | Deraniyagala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.152 |  |
| 2026-12-07 20:08:46 | Peradeniya (Mahaweli Ganga) | 3.90 | 🟢 Normal | -0.185 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)