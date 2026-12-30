# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_13:03:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,635 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 13:03:25 | Moraketiya (Walawe Ganga) | 3.73 | 🟡 Alert | 0.098 | 🔺 Rising |
| 2026-12-30 13:03:19 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:03:11 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:03:04 | Pitabeddara (Nilwala Ganga) | 3.30 | 🟢 Normal | 2.517 | 🔺 Rising |
| 2026-12-30 13:02:59 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.049 |  |
| 2026-12-30 13:02:59 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 13:02:44 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.019 |  |
| 2026-12-30 13:02:32 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | -0.140 |  |
| 2026-12-30 13:02:31 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.081 |  |
| 2026-12-30 13:02:20 | Kuda Oya (Kirindi Oya) | 2.03 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:02:14 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:02:13 | Baddegama (Gin Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-30 13:02:09 | Siyambalanduwa (Heda Oya) | 2.10 | 🟢 Normal | -0.021 |  |
| 2026-12-30 13:01:39 | Thanamalwila (Kirindi Oya) | 2.23 | 🟢 Normal | -0.120 |  |
| 2026-12-30 13:01:32 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-30 13:01:30 | Dunamale (Aththanagalu Oya) | 1.39 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:01:22 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.022 |  |
| 2026-12-30 13:01:12 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-30 13:00:45 | Weraganthota (Mahaweli Ganga) | 0.33 | 🟢 Normal | -0.406 |  |
| 2026-12-30 12:31:07 | Panadugama (Nilwala Ganga) | 3.31 | 🟢 Normal | -0.015 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 13:03:25 | Moraketiya (Walawe Ganga) | 3.73 | 🟡 Alert | 0.098 | 🔺 Rising |
| 2026-12-30 13:01:12 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-30 13:03:04 | Pitabeddara (Nilwala Ganga) | 3.30 | 🟢 Normal | 2.517 | 🔺 Rising |
| 2026-12-30 12:04:53 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | 0.401 | 🔺 Rising |
| 2026-12-30 12:01:10 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.168 | 🔺 Rising |
| 2026-12-30 12:03:46 | Katharagama (Menik Ganga) | 0.64 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-30 12:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.65 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-30 13:02:59 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 12:07:59 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-30 13:01:32 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-30 12:01:46 | Horowpothana (Yan Oya) | 3.02 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 12:09:47 | Rathnapura (Kalu Ganga) | 2.63 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 12:01:24 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:03:19 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:03:46 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:02:14 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:06:16 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 12:02:38 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-30 12:31:07 | Panadugama (Nilwala Ganga) | 3.31 | 🟢 Normal | -0.015 |  |
| 2026-12-30 12:06:29 | Galgamuwa (Mee Oya) | 0.67 | 🟢 Normal | -0.019 |  |
| 2026-12-30 13:02:44 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.019 |  |
| 2026-12-30 12:05:47 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.020 |  |
| 2026-12-30 13:02:09 | Siyambalanduwa (Heda Oya) | 2.10 | 🟢 Normal | -0.021 |  |
| 2026-12-30 13:01:22 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.022 |  |
| 2026-12-30 12:02:07 | Thanthirimale (Malwathu Oya) | 1.60 | 🟢 Normal | -0.029 |  |
| 2026-12-30 13:02:13 | Baddegama (Gin Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-30 12:18:40 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.034 |  |
| 2026-12-30 12:05:26 | Thaldena (Mahaweli Ganga) | 1.45 | 🟢 Normal | -0.037 |  |
| 2026-12-30 13:02:20 | Kuda Oya (Kirindi Oya) | 2.03 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:01:30 | Dunamale (Aththanagalu Oya) | 1.39 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:03:11 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:02:59 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.049 |  |
| 2026-12-30 12:04:16 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | -0.075 |  |
| 2026-12-30 13:02:31 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.081 |  |
| 2026-12-30 12:03:47 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.084 |  |
| 2026-12-30 13:01:39 | Thanamalwila (Kirindi Oya) | 2.23 | 🟢 Normal | -0.120 |  |
| 2026-12-30 13:02:32 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | -0.140 |  |
| 2026-12-30 12:03:46 | Glencourse (Kelani Ganga) | 9.83 | 🟢 Normal | -0.172 |  |
| 2026-12-30 13:00:45 | Weraganthota (Mahaweli Ganga) | 0.33 | 🟢 Normal | -0.406 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)