# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_21:11:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,371 measurements** from **39** stations.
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
| 2026-12-07 21:11:48 | Baddegama (Gin Ganga) | 2.45 | 🟢 Normal | -0.036 |  |
| 2026-12-07 21:11:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:10:43 | Panadugama (Nilwala Ganga) | 5.67 | 🟡 Alert | -0.013 |  |
| 2026-12-07 21:09:20 | Moragaswewa (Deduru Oya) | 4.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:08:16 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 21:07:58 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:07:11 | Horowpothana (Yan Oya) | 6.45 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 21:07:09 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-07 21:07:02 | Peradeniya (Mahaweli Ganga) | 3.79 | 🟢 Normal | -0.113 |  |
| 2026-12-07 21:06:44 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:06:07 | Holombuwa (Kelani Ganga) | 1.90 | 🟢 Normal | -0.158 |  |
| 2026-12-07 21:06:04 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 21:05:38 | Kithulgala (Kelani Ganga) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-07 21:05:29 | Badalgama (Maha Oya) | 4.50 | 🟢 Normal | 0.162 | 🔺 Rising |
| 2026-12-07 21:05:20 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:05:19 | Giriulla (Maha Oya) | 4.40 | 🟢 Normal | -0.051 |  |
| 2026-12-07 21:05:16 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 21:05:12 | Pitabeddara (Nilwala Ganga) | 1.79 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-07 21:04:53 | Thaldena (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-07 21:04:48 | Deraniyagala (Kelani Ganga) | 1.30 | 🟢 Normal | -0.349 |  |
| 2026-12-07 21:04:34 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:04:30 | Glencourse (Kelani Ganga) | 11.60 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-07 21:04:09 | Siyambalanduwa (Heda Oya) | 2.70 | 🟢 Normal | -0.040 |  |
| 2026-12-07 21:03:42 | Nawalapitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:03:41 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-07 21:03:07 | Moragaswewa (Deduru Oya) | 4.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:02:56 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:02:47 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:02:14 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:02:11 | Hanwella (Kelani Ganga) | 2.92 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-07 21:02:09 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | -0.041 |  |
| 2026-12-07 21:01:51 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 21:01:50 | Magura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.011 |  |
| 2026-12-07 21:01:47 | Nakkala (Kumbukkan Oya) | 3.01 | 🟢 Normal | -0.041 |  |
| 2026-12-07 21:01:31 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:01:09 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.021 |  |
| 2026-12-07 21:00:44 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 21:01:51 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 21:06:04 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 21:07:11 | Horowpothana (Yan Oya) | 6.45 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 21:10:43 | Panadugama (Nilwala Ganga) | 5.67 | 🟡 Alert | -0.013 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 21:05:29 | Badalgama (Maha Oya) | 4.50 | 🟢 Normal | 0.162 | 🔺 Rising |
| 2026-12-07 21:02:11 | Hanwella (Kelani Ganga) | 2.92 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-07 21:07:09 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 21:04:53 | Thaldena (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-07 21:04:30 | Glencourse (Kelani Ganga) | 11.60 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-07 21:05:16 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 21:08:16 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 21:05:12 | Pitabeddara (Nilwala Ganga) | 1.79 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-07 21:02:14 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:09:20 | Moragaswewa (Deduru Oya) | 4.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:03:42 | Nawalapitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:02:56 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:06:44 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:01:31 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:05:20 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:07:58 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:02:47 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:04:34 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-07 21:03:41 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-07 21:05:38 | Kithulgala (Kelani Ganga) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-07 21:01:50 | Magura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.011 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:11:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:00:44 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | -0.020 |  |
| 2026-12-07 21:01:09 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.021 |  |
| 2026-12-07 21:11:48 | Baddegama (Gin Ganga) | 2.45 | 🟢 Normal | -0.036 |  |
| 2026-12-07 21:04:09 | Siyambalanduwa (Heda Oya) | 2.70 | 🟢 Normal | -0.040 |  |
| 2026-12-07 21:01:47 | Nakkala (Kumbukkan Oya) | 3.01 | 🟢 Normal | -0.041 |  |
| 2026-12-07 21:02:09 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | -0.041 |  |
| 2026-12-07 21:05:19 | Giriulla (Maha Oya) | 4.40 | 🟢 Normal | -0.051 |  |
| 2026-12-07 21:07:02 | Peradeniya (Mahaweli Ganga) | 3.79 | 🟢 Normal | -0.113 |  |
| 2026-12-07 21:06:07 | Holombuwa (Kelani Ganga) | 1.90 | 🟢 Normal | -0.158 |  |
| 2026-12-07 21:04:48 | Deraniyagala (Kelani Ganga) | 1.30 | 🟢 Normal | -0.349 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)