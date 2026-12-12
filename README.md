# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_14:07:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,553 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 14:07:31 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.011 |  |
| 2026-12-12 14:07:11 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:07:09 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-12 14:06:45 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:06:40 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:05:40 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.619 | 🔺 Rising |
| 2026-12-12 14:05:39 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:05:07 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | -0.019 |  |
| 2026-12-12 14:04:52 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.046 |  |
| 2026-12-12 14:04:36 | Thalgahagoda (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-12 14:04:28 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:03:51 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:50 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:03:37 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:35 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.021 |  |
| 2026-12-12 14:03:25 | Manampitiya (Mahaweli Ganga) | 3.20 | 🟡 Alert | 0.000 |  |
| 2026-12-12 14:03:23 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:03:17 | Dunamale (Aththanagalu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-12 14:03:13 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:04 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:02:48 | Siyambalanduwa (Heda Oya) | 1.90 | 🟢 Normal | -0.128 |  |
| 2026-12-12 14:02:39 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:02:38 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 14:02:30 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | -0.043 |  |
| 2026-12-12 14:02:15 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:02:10 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:02:09 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.210 | 🔺 Rising |
| 2026-12-12 14:02:02 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-12-12 14:01:59 | Moragaswewa (Deduru Oya) | 1.47 | 🟢 Normal | -0.024 |  |
| 2026-12-12 14:01:57 | Weraganthota (Mahaweli Ganga) | -0.25 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-12 14:01:54 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:01:38 | Thanthirimale (Malwathu Oya) | 6.28 | 🟡 Alert | -0.070 |  |
| 2026-12-12 14:01:18 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-12 14:00:11 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 14:03:25 | Manampitiya (Mahaweli Ganga) | 3.20 | 🟡 Alert | 0.000 |  |
| 2026-12-12 14:01:38 | Thanthirimale (Malwathu Oya) | 6.28 | 🟡 Alert | -0.070 |  |
| 2026-12-12 14:05:40 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.619 | 🔺 Rising |
| 2026-12-12 14:02:09 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.210 | 🔺 Rising |
| 2026-12-12 14:01:18 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-12 14:01:57 | Weraganthota (Mahaweli Ganga) | -0.25 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-12 14:07:09 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-12 14:04:36 | Thalgahagoda (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-12 13:00:57 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 14:02:38 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 14:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:01:54 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:01:55 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:06:45 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:02:39 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:05:39 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:37 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:07:11 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:13 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:04 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:51 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 14:03:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:20:01 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.008 |  |
| 2026-12-12 14:02:15 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:06:40 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:04:28 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:03:23 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:02:10 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:03:50 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:00:11 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-12 14:07:31 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.011 |  |
| 2026-12-12 14:05:07 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | -0.019 |  |
| 2026-12-12 14:02:02 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-12-12 14:03:17 | Dunamale (Aththanagalu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-12 14:03:35 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.021 |  |
| 2026-12-12 14:01:59 | Moragaswewa (Deduru Oya) | 1.47 | 🟢 Normal | -0.024 |  |
| 2026-12-12 14:02:30 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | -0.043 |  |
| 2026-12-12 14:04:52 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.046 |  |
| 2026-12-12 14:02:48 | Siyambalanduwa (Heda Oya) | 1.90 | 🟢 Normal | -0.128 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)