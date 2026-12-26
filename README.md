# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_08:26:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,877 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 08:26:02 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:23:15 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-26 08:22:02 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -0.009 |  |
| 2026-12-26 08:20:53 | Magura (Kalu Ganga) | 2.42 | 🟢 Normal | -0.059 |  |
| 2026-12-26 08:19:20 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:12:15 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:09:03 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.028 |  |
| 2026-12-26 08:08:44 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | -0.019 |  |
| 2026-12-26 08:08:21 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.061 |  |
| 2026-12-26 08:07:57 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.023 |  |
| 2026-12-26 08:06:16 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 08:06:05 | Weraganthota (Mahaweli Ganga) | -0.30 | 🟢 Normal | 0.765 | 🔺 Rising |
| 2026-12-26 08:05:52 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.029 |  |
| 2026-12-26 08:05:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-26 08:05:11 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.072 |  |
| 2026-12-26 08:05:10 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | -0.137 |  |
| 2026-12-26 08:04:58 | Panadugama (Nilwala Ganga) | 4.25 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-26 08:04:44 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.124 |  |
| 2026-12-26 08:04:26 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | -0.019 |  |
| 2026-12-26 08:04:12 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:04:02 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-26 08:03:23 | Manampitiya (Mahaweli Ganga) | 3.95 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-26 08:03:22 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:03:11 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:07 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:02:31 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:02:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.098 |  |
| 2026-12-26 08:02:28 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 08:02:14 | Peradeniya (Mahaweli Ganga) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:01:59 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-26 08:01:48 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:01:47 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-26 08:01:26 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-26 08:01:08 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:01:08 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:00:53 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.024 |  |
| 2026-12-26 08:00:38 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 08:03:23 | Manampitiya (Mahaweli Ganga) | 3.95 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-26 08:06:05 | Weraganthota (Mahaweli Ganga) | -0.30 | 🟢 Normal | 0.765 | 🔺 Rising |
| 2026-12-26 08:05:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-26 08:23:15 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-26 06:06:24 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-26 08:04:58 | Panadugama (Nilwala Ganga) | 4.25 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-26 08:01:47 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-26 07:00:53 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-26 08:02:28 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 08:06:16 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-26 08:03:22 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:01:48 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:04:12 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 08:01:08 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:19:20 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:02:31 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:26:02 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-26 07:08:29 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:11 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:03:07 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:00:38 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:01:08 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 08:22:02 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -0.009 |  |
| 2026-12-26 08:04:02 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-26 08:01:26 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-26 08:04:26 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | -0.019 |  |
| 2026-12-26 08:08:44 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | -0.019 |  |
| 2026-12-26 08:01:59 | Nakkala (Kumbukkan Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:02:14 | Peradeniya (Mahaweli Ganga) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-12-26 08:07:57 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.023 |  |
| 2026-12-26 08:00:53 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | -0.024 |  |
| 2026-12-26 08:09:03 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.028 |  |
| 2026-12-26 08:05:52 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.029 |  |
| 2026-12-26 08:20:53 | Magura (Kalu Ganga) | 2.42 | 🟢 Normal | -0.059 |  |
| 2026-12-26 08:08:21 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.061 |  |
| 2026-12-26 08:05:11 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.072 |  |
| 2026-12-26 08:02:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.098 |  |
| 2026-12-26 08:04:44 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.124 |  |
| 2026-12-26 08:05:10 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | -0.137 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)