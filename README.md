# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_14:14:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,951 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 14:14:19 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:12:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-18 14:11:56 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:10:53 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:10:50 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.025 |  |
| 2026-12-18 14:10:29 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-18 14:10:27 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:08:58 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:08:44 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.012 |  |
| 2026-12-18 14:08:41 | Padiyathalawa (Maduru Oya) | 1.19 | 🟢 Normal | 0.226 | 🔺 Rising |
| 2026-12-18 14:07:06 | Magura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.014 |  |
| 2026-12-18 14:07:04 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 14:06:57 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.046 |  |
| 2026-12-18 14:06:35 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-18 14:06:33 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.068 |  |
| 2026-12-18 14:06:04 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:06:00 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 14:05:51 | Thanthirimale (Malwathu Oya) | 2.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:05:37 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:04:40 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-18 14:04:39 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:04:33 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.135 |  |
| 2026-12-18 14:04:20 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:04:14 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.011 |  |
| 2026-12-18 14:04:03 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-18 14:03:27 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.020 |  |
| 2026-12-18 14:02:56 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:56 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:40 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2026-12-18 14:02:36 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:31 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:31 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | -0.011 |  |
| 2026-12-18 14:02:13 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:01:52 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:01:47 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 14:01:28 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-18 14:01:00 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.011 |  |
| 2026-12-18 14:00:59 | Nakkala (Kumbukkan Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:00:50 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | -0.023 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 14:08:41 | Padiyathalawa (Maduru Oya) | 1.19 | 🟢 Normal | 0.226 | 🔺 Rising |
| 2026-12-18 14:12:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.35 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-18 14:06:35 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-18 14:07:04 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 14:01:47 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 14:06:00 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 14:04:20 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:00:59 | Nakkala (Kumbukkan Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:14:19 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:01:52 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 13:07:56 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:06:04 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:56 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:11:56 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:10:53 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:36 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:05:37 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:04:39 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:05:51 | Thanthirimale (Malwathu Oya) | 2.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:56 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:08:58 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:10:27 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:02:31 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 14:10:29 | Moraketiya (Walawe Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-18 14:04:03 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-18 14:04:40 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-18 14:01:28 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-18 14:02:31 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | -0.011 |  |
| 2026-12-18 14:01:00 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.011 |  |
| 2026-12-18 14:04:14 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.011 |  |
| 2026-12-18 14:08:44 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.012 |  |
| 2026-12-18 14:07:06 | Magura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.014 |  |
| 2026-12-18 14:02:40 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2026-12-18 14:03:27 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.020 |  |
| 2026-12-18 14:00:50 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | -0.023 |  |
| 2026-12-18 14:10:50 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.025 |  |
| 2026-12-18 14:06:57 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.046 |  |
| 2026-12-18 14:06:33 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.068 |  |
| 2026-12-18 14:04:33 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.135 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)