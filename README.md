# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_13:23:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,654 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 13:23:27 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:22:22 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.038 |  |
| 2026-12-30 13:14:46 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | -12.974 |  |
| 2026-12-30 13:10:57 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | -0.009 |  |
| 2026-12-30 13:09:57 | Horowpothana (Yan Oya) | 3.04 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 13:09:12 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 13:07:46 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | -0.029 |  |
| 2026-12-30 13:07:24 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:06:55 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.174 | 🔺 Rising |
| 2026-12-30 13:05:39 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.047 |  |
| 2026-12-30 13:05:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | -0.029 |  |
| 2026-12-30 13:05:22 | Ellagawa (Kalu Ganga) | 5.23 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-30 13:05:10 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 13:04:44 | Thanthirimale (Malwathu Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-30 13:04:37 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.118 |  |
| 2026-12-30 13:04:20 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-30 13:04:16 | Rathnapura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.033 |  |
| 2026-12-30 13:03:59 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:03:57 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:03:25 | Moraketiya (Walawe Ganga) | 3.73 | 🟡 Alert | 0.098 | 🔺 Rising |
| 2026-12-30 13:03:19 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:03:11 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:03:04 | Pitabeddara (Nilwala Ganga) | 3.30 | 🟢 Normal | -12.974 |  |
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

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 13:03:25 | Moraketiya (Walawe Ganga) | 3.73 | 🟡 Alert | 0.098 | 🔺 Rising |
| 2026-12-30 13:01:12 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-30 13:06:55 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.174 | 🔺 Rising |
| 2026-12-30 13:04:20 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-30 13:05:22 | Ellagawa (Kalu Ganga) | 5.23 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-30 13:02:59 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 13:05:10 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 13:01:32 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-30 13:09:12 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 13:09:57 | Horowpothana (Yan Oya) | 3.04 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 13:03:59 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:03:19 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:02:14 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:07:24 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:23:27 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 13:10:57 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | -0.009 |  |
| 2026-12-30 12:31:07 | Panadugama (Nilwala Ganga) | 3.31 | 🟢 Normal | -0.015 |  |
| 2026-12-30 13:04:44 | Thanthirimale (Malwathu Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-30 13:02:44 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.019 |  |
| 2026-12-30 13:02:09 | Siyambalanduwa (Heda Oya) | 2.10 | 🟢 Normal | -0.021 |  |
| 2026-12-30 13:01:22 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.022 |  |
| 2026-12-30 13:05:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | -0.029 |  |
| 2026-12-30 13:07:46 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | -0.029 |  |
| 2026-12-30 13:02:13 | Baddegama (Gin Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-30 13:04:16 | Rathnapura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.033 |  |
| 2026-12-30 12:18:40 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.034 |  |
| 2026-12-30 13:22:22 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.038 |  |
| 2026-12-30 13:02:20 | Kuda Oya (Kirindi Oya) | 2.03 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:01:30 | Dunamale (Aththanagalu Oya) | 1.39 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:03:11 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:03:57 | Nakkala (Kumbukkan Oya) | 1.98 | 🟢 Normal | -0.040 |  |
| 2026-12-30 13:05:39 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.047 |  |
| 2026-12-30 13:02:59 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.049 |  |
| 2026-12-30 13:02:31 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.081 |  |
| 2026-12-30 13:04:37 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.118 |  |
| 2026-12-30 13:01:39 | Thanamalwila (Kirindi Oya) | 2.23 | 🟢 Normal | -0.120 |  |
| 2026-12-30 13:02:32 | Giriulla (Maha Oya) | 1.69 | 🟢 Normal | -0.140 |  |
| 2026-12-30 13:00:45 | Weraganthota (Mahaweli Ganga) | 0.33 | 🟢 Normal | -0.406 |  |
| 2026-12-30 13:14:46 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | -12.974 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)