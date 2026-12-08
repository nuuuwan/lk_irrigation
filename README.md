# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_11:03:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,864 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 11:03:15 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 11:03:05 | Weraganthota (Mahaweli Ganga) | 0.34 | 🟢 Normal | -0.077 |  |
| 2026-12-08 11:02:43 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:02:35 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-08 11:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 11:02:07 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:01:59 | Moragaswewa (Deduru Oya) | 5.45 | 🟡 Alert | 0.145 | 🔺 Rising |
| 2026-12-08 11:01:57 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.031 |  |
| 2026-12-08 11:01:52 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:01:37 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:28 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:01:22 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:09 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 11:01:01 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:00:58 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.060 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 11:01:09 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 09:06:35 | Manampitiya (Mahaweli Ganga) | 5.05 | 🟠 Minor Flood | -0.030 |  |
| 2026-12-08 11:01:59 | Moragaswewa (Deduru Oya) | 5.45 | 🟡 Alert | 0.145 | 🔺 Rising |
| 2026-12-08 10:21:09 | Horowpothana (Yan Oya) | 6.88 | 🟡 Alert | 0.023 | 🔺 Rising |
| 2026-12-08 10:02:28 | Panadugama (Nilwala Ganga) | 5.21 | 🟡 Alert | -0.040 |  |
| 2026-12-08 10:01:10 | Thanthirimale (Malwathu Oya) | 3.25 | 🟢 Normal | 0.270 | 🔺 Rising |
| 2026-12-08 10:12:05 | Galgamuwa (Mee Oya) | 4.42 | 🟢 Normal | 0.194 | 🔺 Rising |
| 2026-12-08 11:02:35 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-08 11:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 10:04:04 | Katharagama (Menik Ganga) | 0.65 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-08 11:00:58 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 11:03:15 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 11:02:43 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:02:07 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 10:07:22 | Pitabeddara (Nilwala Ganga) | 1.59 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 10:04:02 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 10:09:33 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:01 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:28 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:37 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:22 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 10:08:58 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.009 |  |
| 2026-12-08 11:01:52 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-08 10:07:24 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-08 10:01:49 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | -0.010 |  |
| 2026-12-08 10:07:25 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-08 10:03:43 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.022 |  |
| 2026-12-08 10:02:06 | Giriulla (Maha Oya) | 2.87 | 🟢 Normal | -0.031 |  |
| 2026-12-08 10:04:17 | Badalgama (Maha Oya) | 3.97 | 🟢 Normal | -0.031 |  |
| 2026-12-08 11:01:57 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.031 |  |
| 2026-12-08 10:03:50 | Baddegama (Gin Ganga) | 2.07 | 🟢 Normal | -0.041 |  |
| 2026-12-08 10:00:07 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.044 |  |
| 2026-12-08 10:05:05 | Hanwella (Kelani Ganga) | 2.77 | 🟢 Normal | -0.068 |  |
| 2026-12-08 10:06:57 | Glencourse (Kelani Ganga) | 10.70 | 🟢 Normal | -0.068 |  |
| 2026-12-08 11:03:05 | Weraganthota (Mahaweli Ganga) | 0.34 | 🟢 Normal | -0.077 |  |
| 2026-12-08 10:04:49 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.079 |  |
| 2026-12-08 10:03:20 | Padiyathalawa (Maduru Oya) | 2.90 | 🟢 Normal | -0.211 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)