# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_08:35:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,230 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 08:35:56 | Moragaswewa (Deduru Oya) | 3.05 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-13 08:19:25 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:13:59 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | -0.009 |  |
| 2026-12-13 08:13:00 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | -0.032 |  |
| 2026-12-13 08:10:35 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.103 |  |
| 2026-12-13 08:09:34 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-13 08:07:31 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:06:38 | Glencourse (Kelani Ganga) | 10.36 | 🟢 Normal | -0.075 |  |
| 2026-12-13 08:06:30 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.051 |  |
| 2026-12-13 08:06:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | -0.073 |  |
| 2026-12-13 08:06:23 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:05:45 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:05:27 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.133 |  |
| 2026-12-13 08:05:23 | Panadugama (Nilwala Ganga) | 3.52 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-13 08:05:17 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.038 |  |
| 2026-12-13 08:04:28 | Badalgama (Maha Oya) | 2.96 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 08:04:02 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:54 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:42 | Manampitiya (Mahaweli Ganga) | 4.79 | 🟠 Minor Flood | 0.135 | 🔺 Rising |
| 2026-12-13 08:03:41 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | -0.069 |  |
| 2026-12-13 08:03:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:31 | Nakkala (Kumbukkan Oya) | 1.78 | 🟢 Normal | -0.038 |  |
| 2026-12-13 08:03:16 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:03:16 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:03:12 | Weraganthota (Mahaweli Ganga) | 0.55 | 🟢 Normal | -0.059 |  |
| 2026-12-13 08:03:12 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:08 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 08:03:06 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 08:02:37 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-13 08:02:30 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.082 |  |
| 2026-12-13 08:02:25 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:02:23 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:02:07 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:01:44 | Thanthirimale (Malwathu Oya) | 3.10 | 🟢 Normal | -0.030 |  |
| 2026-12-13 08:01:37 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:01:28 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:01:08 | Siyambalanduwa (Heda Oya) | 1.42 | 🟢 Normal | -0.065 |  |
| 2026-12-13 08:00:40 | Putupaula (Kalu Ganga) | 0.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 08:00:08 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 08:03:42 | Manampitiya (Mahaweli Ganga) | 4.79 | 🟠 Minor Flood | 0.135 | 🔺 Rising |
| 2026-12-13 08:35:56 | Moragaswewa (Deduru Oya) | 3.05 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-13 08:05:23 | Panadugama (Nilwala Ganga) | 3.52 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-13 08:00:40 | Putupaula (Kalu Ganga) | 0.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 08:03:08 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 08:03:06 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 08:04:28 | Badalgama (Maha Oya) | 2.96 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-13 08:00:08 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:04:02 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:01:28 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:54 | Galgamuwa (Mee Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:01:37 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:07:31 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:02:07 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:19:25 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:05:45 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:06:23 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:03:12 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:02:25 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-13 08:13:59 | Katharagama (Menik Ganga) | 0.03 | 🟢 Normal | -0.009 |  |
| 2026-12-13 08:09:34 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-13 08:03:16 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:02:23 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:03:16 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -0.020 |  |
| 2026-12-13 08:02:37 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.021 |  |
| 2026-12-13 08:01:44 | Thanthirimale (Malwathu Oya) | 3.10 | 🟢 Normal | -0.030 |  |
| 2026-12-13 08:13:00 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | -0.032 |  |
| 2026-12-13 08:03:31 | Nakkala (Kumbukkan Oya) | 1.78 | 🟢 Normal | -0.038 |  |
| 2026-12-13 08:05:17 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.038 |  |
| 2026-12-13 08:06:30 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.051 |  |
| 2026-12-13 08:03:12 | Weraganthota (Mahaweli Ganga) | 0.55 | 🟢 Normal | -0.059 |  |
| 2026-12-13 08:01:08 | Siyambalanduwa (Heda Oya) | 1.42 | 🟢 Normal | -0.065 |  |
| 2026-12-13 08:03:41 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | -0.069 |  |
| 2026-12-13 08:06:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | -0.073 |  |
| 2026-12-13 08:06:38 | Glencourse (Kelani Ganga) | 10.36 | 🟢 Normal | -0.075 |  |
| 2026-12-13 08:02:30 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.082 |  |
| 2026-12-13 08:10:35 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.103 |  |
| 2026-12-13 08:05:27 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.133 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)