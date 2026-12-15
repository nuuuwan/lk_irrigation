# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_19:23:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,457 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 19:23:46 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:14:47 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-15 19:13:59 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-12-15 19:09:26 | Badalgama (Maha Oya) | 3.46 | 🟢 Normal | -0.054 |  |
| 2026-12-15 19:07:17 | Ellagawa (Kalu Ganga) | 7.70 | 🟢 Normal | 0.277 | 🔺 Rising |
| 2026-12-15 19:07:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.26 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-15 19:06:40 | Giriulla (Maha Oya) | 2.25 | 🟢 Normal | -0.009 |  |
| 2026-12-15 19:06:31 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | -0.129 |  |
| 2026-12-15 19:06:15 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.009 |  |
| 2026-12-15 19:05:44 | Peradeniya (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 19:05:30 | Deraniyagala (Kelani Ganga) | 1.35 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-15 19:05:15 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:05:08 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:05:07 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 19:04:24 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 19:04:07 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -0.020 |  |
| 2026-12-15 19:03:47 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:03:45 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:03:41 | Padiyathalawa (Maduru Oya) | 1.24 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 19:03:34 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.074 |  |
| 2026-12-15 19:03:28 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:03:26 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-15 19:03:12 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-15 19:02:57 | Rathnapura (Kalu Ganga) | 2.73 | 🟢 Normal | -0.031 |  |
| 2026-12-15 19:02:56 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 19:02:55 | Moragaswewa (Deduru Oya) | 3.50 | 🟢 Normal | -0.072 |  |
| 2026-12-15 19:02:29 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:01:50 | Nagalagam Street (Kelani Ganga) | 0.62 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-15 19:01:48 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:01:46 | Magura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 19:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:00:51 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:00:48 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.060 |  |
| 2026-12-15 19:00:40 | Manampitiya (Mahaweli Ganga) | 3.11 | 🟡 Alert | -0.010 |  |
| 2026-12-15 19:00:26 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:00:09 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:59:34 | Thawalama (Gin Ganga) | 2.14 | 🟢 Normal | 0.049 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 19:13:59 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-12-15 19:00:40 | Manampitiya (Mahaweli Ganga) | 3.11 | 🟡 Alert | -0.010 |  |
| 2026-12-15 19:07:17 | Ellagawa (Kalu Ganga) | 7.70 | 🟢 Normal | 0.277 | 🔺 Rising |
| 2026-12-15 19:03:12 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-15 19:02:56 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 19:05:30 | Deraniyagala (Kelani Ganga) | 1.35 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-15 18:59:34 | Thawalama (Gin Ganga) | 2.14 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-15 19:07:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.26 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-15 19:04:24 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 19:05:07 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 19:03:41 | Padiyathalawa (Maduru Oya) | 1.24 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 19:14:47 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-15 19:01:50 | Nagalagam Street (Kelani Ganga) | 0.62 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-15 19:05:44 | Peradeniya (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 19:00:26 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:00:51 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:02:29 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:23:46 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:05:15 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:03:28 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 19:06:40 | Giriulla (Maha Oya) | 2.25 | 🟢 Normal | -0.009 |  |
| 2026-12-15 19:06:15 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.009 |  |
| 2026-12-15 19:05:08 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:01:48 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:03:45 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:03:47 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-15 19:01:46 | Magura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 19:04:07 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -0.020 |  |
| 2026-12-15 19:03:26 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-15 19:02:57 | Rathnapura (Kalu Ganga) | 2.73 | 🟢 Normal | -0.031 |  |
| 2026-12-15 19:09:26 | Badalgama (Maha Oya) | 3.46 | 🟢 Normal | -0.054 |  |
| 2026-12-15 19:00:48 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.060 |  |
| 2026-12-15 19:02:55 | Moragaswewa (Deduru Oya) | 3.50 | 🟢 Normal | -0.072 |  |
| 2026-12-15 19:03:34 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.074 |  |
| 2026-12-15 19:06:31 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | -0.129 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)