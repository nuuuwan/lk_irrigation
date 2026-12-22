# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_03:02:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,987 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 03:02:57 | Glencourse (Kelani Ganga) | 9.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 03:02:30 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:02:26 | Manampitiya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-23 03:02:14 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 03:02:12 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.005 |  |
| 2026-12-23 03:01:45 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:01:42 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:01:38 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-23 03:00:57 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:00:56 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:00:52 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:59:15 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:59:14 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:59:13 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:59:12 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:56:00 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:49:42 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.012 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 02:04:49 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-23 02:04:17 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-23 02:14:12 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-23 03:02:57 | Glencourse (Kelani Ganga) | 9.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 03:02:14 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-23 02:21:59 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-23 02:01:36 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-23 03:00:52 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:01:42 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:00:57 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:00:56 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:01 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:59:15 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:07:27 | Magura (Kalu Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 01:13:01 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:07:33 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:03:49 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:08:54 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:01:12 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:53 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:03 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:02:17 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:02:30 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:01:07 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:08:46 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:01:45 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 02:06:29 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-23 03:02:12 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.005 |  |
| 2026-12-23 02:04:31 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-23 03:01:38 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-23 02:49:42 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.012 |  |
| 2026-12-23 02:02:10 | Moraketiya (Walawe Ganga) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-23 03:02:26 | Manampitiya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-23 02:03:50 | Thawalama (Gin Ganga) | 1.69 | 🟢 Normal | -0.021 |  |
| 2026-12-23 02:02:23 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -36.000 |  |
| 2026-12-23 02:18:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.91 | 🟢 Normal | -71.265 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)