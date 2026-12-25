# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_00:14:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,589 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 00:14:59 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-26 00:14:57 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-26 00:14:01 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-26 00:13:41 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-26 00:13:16 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-26 00:11:39 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.038 |  |
| 2026-12-26 00:11:38 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-26 00:09:31 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 00:09:19 | Hanwella (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:08:44 | Ellagawa (Kalu Ganga) | 4.79 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 00:08:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 00:08:08 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:07:16 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:06:36 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 00:05:43 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-26 00:05:35 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:05:16 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-12-26 00:05:01 | Thaldena (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.028 |  |
| 2026-12-26 00:04:56 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.645 | 🔺 Rising |
| 2026-12-26 00:04:49 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-26 00:04:25 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-26 00:04:15 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 00:03:24 | Siyambalanduwa (Heda Oya) | 3.42 | 🟢 Normal | -0.208 |  |
| 2026-12-26 00:03:20 | Manampitiya (Mahaweli Ganga) | 3.82 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-26 00:02:51 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:49 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:47 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 00:02:37 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:26 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:22 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:16 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 00:01:52 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:33 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:33 | Moragaswewa (Deduru Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:31 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:17 | Nakkala (Kumbukkan Oya) | 2.51 | 🟢 Normal | -0.062 |  |
| 2026-12-26 00:01:06 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-26 00:01:03 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-25 23:59:21 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | 0.645 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 00:03:20 | Manampitiya (Mahaweli Ganga) | 3.82 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-26 00:14:59 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-26 00:04:56 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.645 | 🔺 Rising |
| 2026-12-26 00:01:06 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-26 00:13:41 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-26 00:05:43 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-26 00:14:01 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-26 00:11:38 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-26 00:04:25 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-26 00:04:49 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-26 00:01:03 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-26 00:08:44 | Ellagawa (Kalu Ganga) | 4.79 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 00:02:16 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 00:02:47 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 00:08:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 00:04:15 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 00:09:31 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 00:06:36 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 00:08:08 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:33 | Moragaswewa (Deduru Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:52 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:01:31 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:37 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:51 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:09:19 | Hanwella (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:05:35 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:22 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:26 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:07:16 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:02:49 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 00:13:16 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-26 00:05:16 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-12-26 00:05:01 | Thaldena (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.028 |  |
| 2026-12-26 00:11:39 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.038 |  |
| 2026-12-26 00:01:17 | Nakkala (Kumbukkan Oya) | 2.51 | 🟢 Normal | -0.062 |  |
| 2026-12-26 00:03:24 | Siyambalanduwa (Heda Oya) | 3.42 | 🟢 Normal | -0.208 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)