# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_02:12:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,634 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 02:12:13 | Panadugama (Nilwala Ganga) | 6.17 | 🟠 Minor Flood | 0.051 | 🔺 Rising |
| 2026-12-07 02:11:43 | Pitabeddara (Nilwala Ganga) | 3.60 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:09:49 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-07 02:09:48 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | -0.048 |  |
| 2026-12-07 02:09:14 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | -0.089 |  |
| 2026-12-07 02:09:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | -0.350 |  |
| 2026-12-07 02:08:41 | Moraketiya (Walawe Ganga) | 2.24 | 🟢 Normal | -0.212 |  |
| 2026-12-07 02:08:33 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-07 02:07:42 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-07 02:07:27 | Katharagama (Menik Ganga) | 0.12 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-07 02:07:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.20 | 🟢 Normal | -0.350 |  |
| 2026-12-07 02:06:34 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.115 |  |
| 2026-12-07 02:05:55 | Badalgama (Maha Oya) | 3.75 | 🟢 Normal | 0.565 | 🔺 Rising |
| 2026-12-07 02:05:28 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-07 02:04:44 | Nawalapitiya (Mahaweli Ganga) | 1.42 | 🟢 Normal | -0.028 |  |
| 2026-12-07 02:04:20 | Nakkala (Kumbukkan Oya) | 2.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-07 02:04:13 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:04:12 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:03:55 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:03:31 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:03:26 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.040 |  |
| 2026-12-07 02:03:04 | Rathnapura (Kalu Ganga) | 2.29 | 🟢 Normal | -0.063 |  |
| 2026-12-07 02:02:55 | Siyambalanduwa (Heda Oya) | 3.10 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-07 02:02:33 | Giriulla (Maha Oya) | 3.36 | 🟢 Normal | -0.168 |  |
| 2026-12-07 02:01:42 | Moragaswewa (Deduru Oya) | 4.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 02:01:33 | Ellagawa (Kalu Ganga) | 6.05 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-07 02:01:29 | Manampitiya (Mahaweli Ganga) | 4.58 | 🟠 Minor Flood | 0.084 | 🔺 Rising |
| 2026-12-07 02:01:26 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-07 02:01:25 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:01:22 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | -0.100 |  |
| 2026-12-07 02:01:09 | Peradeniya (Mahaweli Ganga) | 3.65 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:49:04 | Thawalama (Gin Ganga) | 3.17 | 🟢 Normal | 0.069 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 02:01:29 | Manampitiya (Mahaweli Ganga) | 4.58 | 🟠 Minor Flood | 0.084 | 🔺 Rising |
| 2026-12-07 02:12:13 | Panadugama (Nilwala Ganga) | 6.17 | 🟠 Minor Flood | 0.051 | 🔺 Rising |
| 2026-12-07 01:00:15 | Thalgahagoda (Nilwala Ganga) | 1.58 | 🟡 Alert | 0.024 | 🔺 Rising |
| 2026-12-07 02:08:33 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-07 02:05:55 | Badalgama (Maha Oya) | 3.75 | 🟢 Normal | 0.565 | 🔺 Rising |
| 2026-12-07 02:05:28 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-07 02:01:33 | Ellagawa (Kalu Ganga) | 6.05 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-07 02:02:55 | Siyambalanduwa (Heda Oya) | 3.10 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-07 01:49:04 | Thawalama (Gin Ganga) | 3.17 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-07 02:07:27 | Katharagama (Menik Ganga) | 0.12 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-07 00:06:49 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-07 02:09:49 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-07 02:04:20 | Nakkala (Kumbukkan Oya) | 2.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-07 01:03:19 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 02:01:42 | Moragaswewa (Deduru Oya) | 4.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 02:07:42 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-07 02:04:12 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:01:25 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:11:43 | Pitabeddara (Nilwala Ganga) | 3.60 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:03:31 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:03:55 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:04:13 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 02:01:09 | Peradeniya (Mahaweli Ganga) | 3.65 | 🟢 Normal | -0.020 |  |
| 2026-12-07 01:02:30 | Thaldena (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2026-12-07 02:04:44 | Nawalapitiya (Mahaweli Ganga) | 1.42 | 🟢 Normal | -0.028 |  |
| 2026-12-07 02:01:26 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-07 02:03:26 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.040 |  |
| 2026-12-07 02:09:48 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | -0.048 |  |
| 2026-12-07 02:03:04 | Rathnapura (Kalu Ganga) | 2.29 | 🟢 Normal | -0.063 |  |
| 2026-12-07 02:09:14 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | -0.089 |  |
| 2026-12-07 02:01:22 | Glencourse (Kelani Ganga) | 11.00 | 🟢 Normal | -0.100 |  |
| 2026-12-07 02:06:34 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.115 |  |
| 2026-12-07 02:02:33 | Giriulla (Maha Oya) | 3.36 | 🟢 Normal | -0.168 |  |
| 2026-12-07 02:08:41 | Moraketiya (Walawe Ganga) | 2.24 | 🟢 Normal | -0.212 |  |
| 2026-12-07 02:09:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | -0.350 |  |
| 2026-12-07 00:12:51 | Urawa (Nilwala Ganga) | 2.10 | 🟢 Normal | -15.652 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)