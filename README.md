# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_22:22:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,252 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 22:22:30 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:10:42 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:10:07 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-18 22:09:35 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-18 22:08:58 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:08:19 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:07:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -0.039 |  |
| 2026-12-18 22:06:23 | Rathnapura (Kalu Ganga) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-18 22:06:13 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2026-12-18 22:06:07 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 22:05:44 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:05:41 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-18 22:05:40 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 22:05:18 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.031 |  |
| 2026-12-18 22:05:16 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:05:06 | Dunamale (Aththanagalu Oya) | 1.50 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-18 22:05:05 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:04:54 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:04:29 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:04:28 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 22:03:57 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 22:03:55 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:03:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:03:13 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:02:51 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:02:49 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:02:48 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 22:02:46 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-18 22:02:10 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:01:56 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:01:31 | Ellagawa (Kalu Ganga) | 4.90 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:01:14 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:00:52 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:00:32 | Magura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 22:05:06 | Dunamale (Aththanagalu Oya) | 1.50 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2026-12-18 22:10:07 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-18 22:09:35 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-18 18:01:35 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-18 22:05:41 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-18 22:06:07 | Glencourse (Kelani Ganga) | 9.80 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 21:04:23 | Peradeniya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 22:03:57 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 22:02:46 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-18 22:02:48 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 22:05:40 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 22:04:28 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 22:05:16 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:00:52 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:01:56 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:02:51 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:05:05 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-18 18:05:14 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:08:19 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:03:13 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:01:31 | Ellagawa (Kalu Ganga) | 4.90 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:03:55 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:22:30 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:03:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:08:58 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:04:54 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:05:44 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:02:49 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-18 22:04:29 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:02:10 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:01:14 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:00:32 | Magura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-18 18:02:23 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-18 22:06:23 | Rathnapura (Kalu Ganga) | 1.31 | 🟢 Normal | -0.011 |  |
| 2026-12-18 22:06:13 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.011 |  |
| 2026-12-18 22:05:18 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.031 |  |
| 2026-12-18 22:07:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -0.039 |  |
| 2026-12-18 21:05:29 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.122 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)