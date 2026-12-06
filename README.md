# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_11:21:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,076 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **43** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 11:21:01 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:18:10 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.521 | 🔺 Rising |
| 2026-12-06 11:17:42 | Magura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.010 |  |
| 2026-12-06 11:15:31 | Horowpothana (Yan Oya) | 5.27 | 🟢 Normal | 0.135 | 🔺 Rising |
| 2026-12-06 11:13:23 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | -0.005 |  |
| 2026-12-06 11:10:22 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:09:48 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.009 |  |
| 2026-12-06 11:09:44 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.096 |  |
| 2026-12-06 11:09:32 | Padiyathalawa (Maduru Oya) | 1.98 | 🟢 Normal | 0.204 | 🔺 Rising |
| 2026-12-06 11:09:29 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:08:45 | Baddegama (Gin Ganga) | 2.30 | 🟢 Normal | -0.047 |  |
| 2026-12-06 11:08:20 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.038 |  |
| 2026-12-06 11:06:58 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:05:37 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | -0.135 |  |
| 2026-12-06 11:05:29 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:05:24 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:05:06 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:53 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 11:04:50 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:38 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:34 | Moragaswewa (Deduru Oya) | 4.42 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:21 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:19 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.025 |  |
| 2026-12-06 11:04:18 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:10 | Manampitiya (Mahaweli Ganga) | 4.27 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-06 11:04:01 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:00 | Panadugama (Nilwala Ganga) | 4.65 | 🟢 Normal | -0.038 |  |
| 2026-12-06 11:03:56 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.033 |  |
| 2026-12-06 11:03:39 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:03:38 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-06 11:03:33 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-06 11:03:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.62 | 🟢 Normal | -0.070 |  |
| 2026-12-06 11:03:20 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-06 11:02:56 | Weraganthota (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.261 |  |
| 2026-12-06 11:02:48 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-06 11:02:47 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:02:45 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.053 |  |
| 2026-12-06 11:02:45 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.068 |  |
| 2026-12-06 11:02:27 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 11:02:22 | Moragaswewa (Deduru Oya) | 4.42 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:01:26 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.032 |  |
| 2026-12-06 11:00:56 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 11:18:10 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.521 | 🔺 Rising |
| 2026-12-06 11:04:10 | Manampitiya (Mahaweli Ganga) | 4.27 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-06 11:09:32 | Padiyathalawa (Maduru Oya) | 1.98 | 🟢 Normal | 0.204 | 🔺 Rising |
| 2026-12-06 11:15:31 | Horowpothana (Yan Oya) | 5.27 | 🟢 Normal | 0.135 | 🔺 Rising |
| 2026-12-06 11:04:53 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 11:03:20 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-06 11:02:27 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 11:05:29 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:34 | Moragaswewa (Deduru Oya) | 4.42 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:02:47 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:06:58 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:05:06 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:00:56 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:01 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:05:24 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:21:01 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:03:39 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:50 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:10:22 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:04:18 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 11:13:23 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | -0.005 |  |
| 2026-12-06 11:09:48 | Dunamale (Aththanagalu Oya) | 1.92 | 🟢 Normal | -0.009 |  |
| 2026-12-06 11:03:38 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-06 11:17:42 | Magura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.010 |  |
| 2026-12-06 11:03:33 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-06 11:02:48 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-06 11:04:19 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.025 |  |
| 2026-12-06 11:01:26 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.032 |  |
| 2026-12-06 11:03:56 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.033 |  |
| 2026-12-06 11:08:20 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.038 |  |
| 2026-12-06 11:04:00 | Panadugama (Nilwala Ganga) | 4.65 | 🟢 Normal | -0.038 |  |
| 2026-12-06 11:08:45 | Baddegama (Gin Ganga) | 2.30 | 🟢 Normal | -0.047 |  |
| 2026-12-06 11:02:45 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.053 |  |
| 2026-12-06 11:02:45 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.068 |  |
| 2026-12-06 11:03:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.62 | 🟢 Normal | -0.070 |  |
| 2026-12-06 11:09:44 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.096 |  |
| 2026-12-06 11:05:37 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | -0.135 |  |
| 2026-12-06 11:02:56 | Weraganthota (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.261 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)