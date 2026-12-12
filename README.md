# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_12:10:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,475 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 12:10:37 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-12 12:09:28 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:09:20 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.019 |  |
| 2026-12-12 12:08:47 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-12 12:08:36 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:07:42 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | -0.019 |  |
| 2026-12-12 12:07:26 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:07:13 | Katharagama (Menik Ganga) | 0.97 | 🟢 Normal | -0.192 |  |
| 2026-12-12 12:06:54 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:05:50 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 12:05:21 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:05:18 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 12:05:17 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-12 12:05:02 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-12 12:04:51 | Ellagawa (Kalu Ganga) | 4.84 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:04:14 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 12:04:01 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:49 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:44 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:41 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:24 | Thanthirimale (Malwathu Oya) | 6.41 | 🟡 Alert | -7.784 |  |
| 2026-12-12 12:03:15 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:03:05 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:02:55 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.057 |  |
| 2026-12-12 12:02:54 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:49 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:47 | Thanthirimale (Malwathu Oya) | 6.49 | 🟡 Alert | -7.784 |  |
| 2026-12-12 12:02:41 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:02:30 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 12:02:20 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:20 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | -0.010 |  |
| 2026-12-12 12:02:16 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:09 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:01:50 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:01:49 | Moragaswewa (Deduru Oya) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-12 12:01:31 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-12 12:00:57 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-12 12:00:47 | Siyambalanduwa (Heda Oya) | 2.06 | 🟢 Normal | 0.043 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 12:02:20 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | -0.010 |  |
| 2026-12-12 12:03:24 | Thanthirimale (Malwathu Oya) | 6.41 | 🟡 Alert | -7.784 |  |
| 2026-12-12 12:01:31 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-12 12:05:17 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-12 12:00:47 | Siyambalanduwa (Heda Oya) | 2.06 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-12 11:19:58 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-12 12:00:57 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-12 12:02:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 12:08:47 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-12 12:05:50 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 12:04:14 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 12:05:18 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 12:02:54 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:16 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:01:50 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:09:28 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:41 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:04:01 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:30 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:44 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:08:36 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:49 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:07:26 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:49 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:05:21 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:20 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:09 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:06:54 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:05 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:02:41 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:04:51 | Ellagawa (Kalu Ganga) | 4.84 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:03:15 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:05:02 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-12 12:09:20 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.019 |  |
| 2026-12-12 12:07:42 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | -0.019 |  |
| 2026-12-12 12:10:37 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-12 12:01:49 | Moragaswewa (Deduru Oya) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-12 12:02:55 | Thalgahagoda (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.057 |  |
| 2026-12-12 12:07:13 | Katharagama (Menik Ganga) | 0.97 | 🟢 Normal | -0.192 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)