# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_12:31:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,616 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 12:31:07 | Panadugama (Nilwala Ganga) | 3.31 | 🟢 Normal | -0.015 |  |
| 2026-12-30 12:18:40 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:09:47 | Rathnapura (Kalu Ganga) | 2.63 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 12:08:43 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.028 |  |
| 2026-12-30 12:07:59 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-30 12:06:43 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.077 |  |
| 2026-12-30 12:06:29 | Galgamuwa (Mee Oya) | 0.67 | 🟢 Normal | -0.019 |  |
| 2026-12-30 12:06:23 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:06:16 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:05:47 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.020 |  |
| 2026-12-30 12:05:26 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.037 |  |
| 2026-12-30 12:04:53 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | 0.401 | 🔺 Rising |
| 2026-12-30 12:04:16 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | -0.075 |  |
| 2026-12-30 12:04:01 | Siyambalanduwa (Heda Oya) | 2.12 | 🟢 Normal | -0.030 |  |
| 2026-12-30 12:03:47 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.084 |  |
| 2026-12-30 12:03:46 | Katharagama (Menik Ganga) | 0.64 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-30 12:03:46 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:03:46 | Glencourse (Kelani Ganga) | 9.83 | 🟢 Normal | -0.172 |  |
| 2026-12-30 12:03:25 | Wellawaya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.029 |  |
| 2026-12-30 12:03:20 | Hanwella (Kelani Ganga) | 1.96 | 🟢 Normal | -0.080 |  |
| 2026-12-30 12:03:08 | Baddegama (Gin Ganga) | 1.48 | 🟢 Normal | -0.020 |  |
| 2026-12-30 12:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-30 12:02:46 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:02:39 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | -0.020 |  |
| 2026-12-30 12:02:38 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-30 12:02:32 | Giriulla (Maha Oya) | 1.83 | 🟢 Normal | -0.129 |  |
| 2026-12-30 12:02:29 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | 0.091 | 🔺 Rising |
| 2026-12-30 12:02:19 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:02:07 | Thanthirimale (Malwathu Oya) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-30 12:02:03 | Moraketiya (Walawe Ganga) | 3.63 | 🟡 Alert | 0.260 | 🔺 Rising |
| 2026-12-30 12:01:54 | Kuda Oya (Kirindi Oya) | 2.07 | 🟢 Normal | -0.079 |  |
| 2026-12-30 12:01:46 | Horowpothana (Yan Oya) | 3.02 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 12:01:43 | Dunamale (Aththanagalu Oya) | 1.43 | 🟢 Normal | -0.051 |  |
| 2026-12-30 12:01:38 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.031 |  |
| 2026-12-30 12:01:26 | Thanamalwila (Kirindi Oya) | 2.35 | 🟢 Normal | -0.075 |  |
| 2026-12-30 12:01:24 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:01:10 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-12-30 12:00:11 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:00:10 | Weraganthota (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.063 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 12:02:03 | Moraketiya (Walawe Ganga) | 3.63 | 🟡 Alert | 0.260 | 🔺 Rising |
| 2026-12-30 12:02:29 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | 0.091 | 🔺 Rising |
| 2026-12-30 12:04:53 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | 0.401 | 🔺 Rising |
| 2026-12-30 12:01:10 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-12-30 12:03:46 | Katharagama (Menik Ganga) | 0.64 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-30 12:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-30 12:07:59 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-30 12:01:46 | Horowpothana (Yan Oya) | 3.02 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 12:09:47 | Rathnapura (Kalu Ganga) | 2.63 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 12:01:24 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:02:19 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:03:46 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:00:11 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:06:16 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:02:38 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-30 12:31:07 | Panadugama (Nilwala Ganga) | 3.31 | 🟢 Normal | -0.015 |  |
| 2026-12-30 12:06:29 | Galgamuwa (Mee Oya) | 0.67 | 🟢 Normal | -0.019 |  |
| 2026-12-30 12:02:39 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | -0.020 |  |
| 2026-12-30 12:03:08 | Baddegama (Gin Ganga) | 1.48 | 🟢 Normal | -0.020 |  |
| 2026-12-30 12:05:47 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.020 |  |
| 2026-12-30 12:08:43 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.028 |  |
| 2026-12-30 12:02:07 | Thanthirimale (Malwathu Oya) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-30 12:03:25 | Wellawaya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.029 |  |
| 2026-12-30 12:04:01 | Siyambalanduwa (Heda Oya) | 2.12 | 🟢 Normal | -0.030 |  |
| 2026-12-30 12:01:38 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.031 |  |
| 2026-12-30 12:02:46 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:06:23 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:18:40 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:05:26 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.037 |  |
| 2026-12-30 12:01:43 | Dunamale (Aththanagalu Oya) | 1.43 | 🟢 Normal | -0.051 |  |
| 2026-12-30 12:00:10 | Weraganthota (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.063 |  |
| 2026-12-30 12:04:16 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | -0.075 |  |
| 2026-12-30 12:01:26 | Thanamalwila (Kirindi Oya) | 2.35 | 🟢 Normal | -0.075 |  |
| 2026-12-30 12:06:43 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.077 |  |
| 2026-12-30 12:01:54 | Kuda Oya (Kirindi Oya) | 2.07 | 🟢 Normal | -0.079 |  |
| 2026-12-30 12:03:20 | Hanwella (Kelani Ganga) | 1.96 | 🟢 Normal | -0.080 |  |
| 2026-12-30 12:03:47 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.084 |  |
| 2026-12-30 12:02:32 | Giriulla (Maha Oya) | 1.83 | 🟢 Normal | -0.129 |  |
| 2026-12-30 12:03:46 | Glencourse (Kelani Ganga) | 9.83 | 🟢 Normal | -0.172 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)