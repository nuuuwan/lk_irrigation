# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_14:16:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,105 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 14:16:09 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.009 |  |
| 2026-12-07 14:12:34 | Panadugama (Nilwala Ganga) | 5.84 | 🟡 Alert | -9.474 |  |
| 2026-12-07 14:12:15 | Panadugama (Nilwala Ganga) | 5.89 | 🟡 Alert | -9.474 |  |
| 2026-12-07 14:09:24 | Badalgama (Maha Oya) | 3.40 | 🟢 Normal | -0.029 |  |
| 2026-12-07 14:09:17 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:08:39 | Horowpothana (Yan Oya) | 6.14 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-07 14:08:26 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | -0.020 |  |
| 2026-12-07 14:08:22 | Deraniyagala (Kelani Ganga) | 1.02 | 🟢 Normal | -0.036 |  |
| 2026-12-07 14:08:00 | Galgamuwa (Mee Oya) | 1.43 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-07 14:07:58 | Moragaswewa (Deduru Oya) | 3.65 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-07 14:07:42 | Peradeniya (Mahaweli Ganga) | 4.60 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:07:37 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:07:33 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | -0.065 |  |
| 2026-12-07 14:07:22 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:07:16 | Holombuwa (Kelani Ganga) | 2.68 | 🟢 Normal | 0.386 | 🔺 Rising |
| 2026-12-07 14:06:09 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | -0.027 |  |
| 2026-12-07 14:05:38 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | -0.019 |  |
| 2026-12-07 14:05:06 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:05:04 | Putupaula (Kalu Ganga) | 0.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 14:04:55 | Weraganthota (Mahaweli Ganga) | 2.84 | 🟢 Normal | 0.220 | 🔺 Rising |
| 2026-12-07 14:04:48 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.010 |  |
| 2026-12-07 14:04:31 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-07 14:04:24 | Kithulgala (Kelani Ganga) | 2.15 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-07 14:04:13 | Thawalama (Gin Ganga) | 2.02 | 🟢 Normal | -0.172 |  |
| 2026-12-07 14:03:57 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 14:03:28 | Ellagawa (Kalu Ganga) | 5.82 | 🟢 Normal | -0.040 |  |
| 2026-12-07 14:03:22 | Hanwella (Kelani Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-07 14:03:20 | Glencourse (Kelani Ganga) | 10.73 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-07 14:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.030 |  |
| 2026-12-07 14:02:34 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:02:27 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:02:22 | Giriulla (Maha Oya) | 2.68 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-07 14:02:09 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:01:57 | Siyambalanduwa (Heda Oya) | 2.61 | 🟢 Normal | -0.174 |  |
| 2026-12-07 14:01:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:01:41 | Nakkala (Kumbukkan Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-07 14:01:29 | Nawalapitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.041 |  |
| 2026-12-07 14:01:21 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 14:01:08 | Manampitiya (Mahaweli Ganga) | 4.91 | 🟠 Minor Flood | 0.162 | 🔺 Rising |
| 2026-12-07 14:01:07 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.033 |  |
| 2026-12-07 14:01:00 | Thanthirimale (Malwathu Oya) | 1.93 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 14:01:08 | Manampitiya (Mahaweli Ganga) | 4.91 | 🟠 Minor Flood | 0.162 | 🔺 Rising |
| 2026-12-07 14:03:57 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 14:08:39 | Horowpothana (Yan Oya) | 6.14 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-07 14:12:34 | Panadugama (Nilwala Ganga) | 5.84 | 🟡 Alert | -9.474 |  |
| 2026-12-07 14:07:16 | Holombuwa (Kelani Ganga) | 2.68 | 🟢 Normal | 0.386 | 🔺 Rising |
| 2026-12-07 14:04:24 | Kithulgala (Kelani Ganga) | 2.15 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-07 14:02:22 | Giriulla (Maha Oya) | 2.68 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-07 14:03:20 | Glencourse (Kelani Ganga) | 10.73 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-07 14:04:55 | Weraganthota (Mahaweli Ganga) | 2.84 | 🟢 Normal | 0.220 | 🔺 Rising |
| 2026-12-07 14:04:31 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-07 14:08:00 | Galgamuwa (Mee Oya) | 1.43 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-07 14:07:58 | Moragaswewa (Deduru Oya) | 3.65 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-07 14:01:21 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 14:05:04 | Putupaula (Kalu Ganga) | 0.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 14:02:27 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:02:09 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:05:06 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:09:17 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:07:37 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:07:42 | Peradeniya (Mahaweli Ganga) | 4.60 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:07:22 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:01:43 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-07 14:16:09 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.009 |  |
| 2026-12-07 14:04:48 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.010 |  |
| 2026-12-07 14:01:41 | Nakkala (Kumbukkan Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-07 14:03:22 | Hanwella (Kelani Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-12-07 14:05:38 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | -0.019 |  |
| 2026-12-07 14:08:26 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | -0.020 |  |
| 2026-12-07 14:01:00 | Thanthirimale (Malwathu Oya) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-12-07 14:06:09 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | -0.027 |  |
| 2026-12-07 14:09:24 | Badalgama (Maha Oya) | 3.40 | 🟢 Normal | -0.029 |  |
| 2026-12-07 14:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.030 |  |
| 2026-12-07 14:01:07 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.033 |  |
| 2026-12-07 14:08:22 | Deraniyagala (Kelani Ganga) | 1.02 | 🟢 Normal | -0.036 |  |
| 2026-12-07 14:03:28 | Ellagawa (Kalu Ganga) | 5.82 | 🟢 Normal | -0.040 |  |
| 2026-12-07 14:01:29 | Nawalapitiya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.041 |  |
| 2026-12-07 14:07:33 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | -0.065 |  |
| 2026-12-07 14:04:13 | Thawalama (Gin Ganga) | 2.02 | 🟢 Normal | -0.172 |  |
| 2026-12-07 14:01:57 | Siyambalanduwa (Heda Oya) | 2.61 | 🟢 Normal | -0.174 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)