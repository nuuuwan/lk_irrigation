# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_02:21:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,970 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 02:21:59 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-23 02:18:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.91 | 🟢 Normal | -71.265 |  |
| 2026-12-23 02:17:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.88 | 🟢 Normal | -71.265 |  |
| 2026-12-23 02:14:12 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-23 02:08:54 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:08:46 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:07:33 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:06:29 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:06:01 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-23 02:04:49 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-23 02:04:43 | Glencourse (Kelani Ganga) | 9.52 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-23 02:04:31 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-23 02:04:17 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-23 02:03:50 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | -0.021 |  |
| 2026-12-23 02:03:49 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:03:48 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:53 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:31 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-23 02:02:23 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -36.000 |  |
| 2026-12-23 02:02:20 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | -36.000 |  |
| 2026-12-23 02:02:17 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:10 | Moraketiya (Walawe Ganga) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-23 02:02:09 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:03 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:01 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:01:36 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-23 02:01:35 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-23 02:01:31 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.794 | 🔺 Rising |
| 2026-12-23 02:01:15 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | -0.011 |  |
| 2026-12-23 02:01:12 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 02:01:31 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.794 | 🔺 Rising |
| 2026-12-23 02:04:49 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-23 02:04:17 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-23 02:04:43 | Glencourse (Kelani Ganga) | 9.52 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-23 02:06:01 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-23 02:14:12 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-22 23:04:21 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-23 02:21:59 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-23 02:01:36 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-23 02:00:18 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:00:58 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:01 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:07:27 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:13:01 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:02:58 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:07:33 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:03:49 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:08:54 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:01:12 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:53 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:03 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:17 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:09 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:01:07 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:00:37 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:08:46 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:06:29 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:04:31 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-23 02:01:35 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-23 02:01:15 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | -0.011 |  |
| 2026-12-23 02:02:10 | Moraketiya (Walawe Ganga) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-23 02:03:50 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | -0.021 |  |
| 2026-12-23 01:06:26 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.022 |  |
| 2026-12-23 02:02:31 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-23 02:02:23 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -36.000 |  |
| 2026-12-23 02:18:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.91 | 🟢 Normal | -71.265 |  |

## River Water Level Charts by Station

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)