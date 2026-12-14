# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_12:13:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,285 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 12:13:36 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:11:44 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 12:09:43 | Magura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.097 |  |
| 2026-12-14 12:08:54 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:08:15 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:07:24 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:07:14 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:05:31 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:05:19 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.030 |  |
| 2026-12-14 12:05:02 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-14 12:04:59 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | -0.070 |  |
| 2026-12-14 12:04:54 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-12-14 12:04:44 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.039 |  |
| 2026-12-14 12:04:43 | Wellawaya (Kirindi Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:04:42 | Moragaswewa (Deduru Oya) | 4.13 | 🟢 Normal | -0.022 |  |
| 2026-12-14 12:04:39 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:04:29 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.048 |  |
| 2026-12-14 12:04:20 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:04:13 | Manampitiya (Mahaweli Ganga) | 3.57 | 🟡 Alert | -0.040 |  |
| 2026-12-14 12:04:06 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:03:50 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 12:03:45 | Weraganthota (Mahaweli Ganga) | 0.09 | 🟢 Normal | -0.146 |  |
| 2026-12-14 12:03:27 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:03:19 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:03:18 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.081 |  |
| 2026-12-14 12:03:09 | Badalgama (Maha Oya) | 3.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 12:03:08 | Thanthirimale (Malwathu Oya) | 2.54 | 🟢 Normal | -0.034 |  |
| 2026-12-14 12:02:55 | Giriulla (Maha Oya) | 2.16 | 🟢 Normal | -0.050 |  |
| 2026-12-14 12:02:48 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.100 |  |
| 2026-12-14 12:02:46 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.042 |  |
| 2026-12-14 12:02:30 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:29 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:21 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-14 12:02:17 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:01 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:01:31 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:00:42 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:00:36 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:56:50 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 12:04:13 | Manampitiya (Mahaweli Ganga) | 3.57 | 🟡 Alert | -0.040 |  |
| 2026-12-14 12:11:44 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 12:03:09 | Badalgama (Maha Oya) | 3.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 12:03:50 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 12:02:17 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:04:43 | Wellawaya (Kirindi Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:30 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:01 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:04:39 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:03:27 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:07:24 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:08:54 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:01:31 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:05:31 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:48 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:00:42 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:03:19 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:02:29 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:13:36 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 12:04:20 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:07:14 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:04:06 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:00:36 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-14 12:05:02 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-14 12:04:54 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-12-14 12:04:42 | Moragaswewa (Deduru Oya) | 4.13 | 🟢 Normal | -0.022 |  |
| 2026-12-14 12:02:21 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-14 12:05:19 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.030 |  |
| 2026-12-14 12:03:08 | Thanthirimale (Malwathu Oya) | 2.54 | 🟢 Normal | -0.034 |  |
| 2026-12-14 12:04:44 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.039 |  |
| 2026-12-14 12:02:46 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.042 |  |
| 2026-12-14 12:04:29 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.048 |  |
| 2026-12-14 12:02:55 | Giriulla (Maha Oya) | 2.16 | 🟢 Normal | -0.050 |  |
| 2026-12-14 12:04:59 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | -0.070 |  |
| 2026-12-14 12:03:18 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.081 |  |
| 2026-12-14 12:09:43 | Magura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.097 |  |
| 2026-12-14 12:02:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.100 |  |
| 2026-12-14 12:03:45 | Weraganthota (Mahaweli Ganga) | 0.09 | 🟢 Normal | -0.146 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)