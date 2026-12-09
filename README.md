# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_07:04:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,608 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 07:04:06 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.102 |  |
| 2026-12-09 07:04:01 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.048 |  |
| 2026-12-09 07:03:23 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.055 |  |
| 2026-12-09 07:03:23 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.155 |  |
| 2026-12-09 07:03:12 | Wellawaya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 07:03:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | -0.048 |  |
| 2026-12-09 07:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.85 | 🟢 Normal | -0.105 |  |
| 2026-12-09 07:02:38 | Siyambalanduwa (Heda Oya) | 2.45 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:36 | Hanwella (Kelani Ganga) | 2.99 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 07:02:35 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:02:21 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:20 | Moraketiya (Walawe Ganga) | 2.55 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-09 07:02:18 | Thanthirimale (Malwathu Oya) | 4.87 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-09 07:02:12 | Kuda Oya (Kirindi Oya) | 1.96 | 🟢 Normal | -0.131 |  |
| 2026-12-09 07:01:57 | Manampitiya (Mahaweli Ganga) | 5.50 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 07:01:56 | Giriulla (Maha Oya) | 3.87 | 🟢 Normal | -0.062 |  |
| 2026-12-09 07:01:54 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:01:32 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:01:25 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-09 07:01:11 | Moragaswewa (Deduru Oya) | 7.85 | 🔴 Major Flood | 0.052 | 🔺 Rising |
| 2026-12-09 07:00:48 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.093 |  |
| 2026-12-09 06:40:40 | Galgamuwa (Mee Oya) | 5.82 | 🟡 Alert | 0.075 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 07:01:11 | Moragaswewa (Deduru Oya) | 7.85 | 🔴 Major Flood | 0.052 | 🔺 Rising |
| 2026-12-09 07:01:57 | Manampitiya (Mahaweli Ganga) | 5.50 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 07:03:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | -0.048 |  |
| 2026-12-09 06:40:40 | Galgamuwa (Mee Oya) | 5.82 | 🟡 Alert | 0.075 | 🔺 Rising |
| 2026-12-09 06:01:43 | Horowpothana (Yan Oya) | 7.20 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 06:10:08 | Padiyathalawa (Maduru Oya) | 3.60 | 🟢 Normal | 180.000 | 🔺 Rising |
| 2026-12-09 06:01:57 | Nakkala (Kumbukkan Oya) | 3.68 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-09 07:02:20 | Moraketiya (Walawe Ganga) | 2.55 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-09 07:02:18 | Thanthirimale (Malwathu Oya) | 4.87 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-09 07:02:36 | Hanwella (Kelani Ganga) | 2.99 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 07:03:12 | Wellawaya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 06:05:50 | Badalgama (Maha Oya) | 4.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 06:07:06 | Norwood (Kelani Ganga) | 1.03 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-09 07:01:32 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:02:35 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:02:17 | Dunamale (Aththanagalu Oya) | 2.72 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:03:18 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:06:25 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:02:21 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:38 | Siyambalanduwa (Heda Oya) | 2.45 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:01:54 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 06:03:59 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.010 |  |
| 2026-12-09 06:11:55 | Holombuwa (Kelani Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-09 07:01:25 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-09 06:02:46 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | -0.022 |  |
| 2026-12-09 06:02:54 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.023 |  |
| 2026-12-09 06:10:51 | Weraganthota (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.024 |  |
| 2026-12-09 06:04:31 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-09 06:02:57 | Glencourse (Kelani Ganga) | 11.31 | 🟢 Normal | -0.039 |  |
| 2026-12-09 06:06:38 | Katharagama (Menik Ganga) | 1.75 | 🟢 Normal | -0.047 |  |
| 2026-12-09 07:04:01 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.048 |  |
| 2026-12-09 07:03:23 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.055 |  |
| 2026-12-09 07:01:56 | Giriulla (Maha Oya) | 3.87 | 🟢 Normal | -0.062 |  |
| 2026-12-09 07:00:48 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.093 |  |
| 2026-12-09 07:04:06 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.102 |  |
| 2026-12-09 07:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.85 | 🟢 Normal | -0.105 |  |
| 2026-12-09 07:02:12 | Kuda Oya (Kirindi Oya) | 1.96 | 🟢 Normal | -0.131 |  |
| 2026-12-09 07:03:23 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.155 |  |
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

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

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

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)