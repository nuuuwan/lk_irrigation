# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_02:03:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,562 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 02:03:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.25 | 🟢 Normal | -0.051 |  |
| 2026-12-17 02:02:47 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:02:25 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:02:14 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | -0.010 |  |
| 2026-12-17 02:02:03 | Moragaswewa (Deduru Oya) | 1.87 | 🟢 Normal | -0.054 |  |
| 2026-12-17 02:01:56 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:55 | Giriulla (Maha Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-17 02:01:51 | Manampitiya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 02:01:42 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:36 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:31 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-17 02:01:25 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-17 02:01:16 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:14 | Ellagawa (Kalu Ganga) | 5.51 | 🟢 Normal | -0.050 |  |
| 2026-12-17 02:01:10 | Padiyathalawa (Maduru Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:09 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.015 |  |
| 2026-12-17 02:00:37 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:00:17 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-17 01:28:58 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.015 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 01:07:09 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-17 02:01:25 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-17 01:04:50 | Thawalama (Gin Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 02:01:51 | Manampitiya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 18:00:40 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:36 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:00:37 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 01:00:36 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-17 00:06:55 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:02:47 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:05:46 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-17 01:01:41 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:02:25 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:10 | Padiyathalawa (Maduru Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:00:17 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-17 00:01:09 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-17 01:07:47 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:03:49 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 23:07:17 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 02:01:56 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-17 01:14:51 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | -0.005 |  |
| 2026-12-17 02:02:14 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | -0.010 |  |
| 2026-12-17 01:11:46 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-17 01:03:16 | Badalgama (Maha Oya) | 2.92 | 🟢 Normal | -0.010 |  |
| 2026-12-17 02:01:31 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-17 01:28:58 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.015 |  |
| 2026-12-17 02:01:09 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.015 |  |
| 2026-12-17 00:13:03 | Panadugama (Nilwala Ganga) | 3.80 | 🟢 Normal | -0.018 |  |
| 2026-12-17 00:10:00 | Putupaula (Kalu Ganga) | 0.92 | 🟢 Normal | -0.019 |  |
| 2026-12-17 01:03:51 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-17 02:01:55 | Giriulla (Maha Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-17 01:02:59 | Rathnapura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-17 01:17:30 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.026 |  |
| 2026-12-17 01:14:48 | Hanwella (Kelani Ganga) | 2.00 | 🟢 Normal | -0.026 |  |
| 2026-12-16 23:16:05 | Baddegama (Gin Ganga) | 1.77 | 🟢 Normal | -0.047 |  |
| 2026-12-17 02:01:14 | Ellagawa (Kalu Ganga) | 5.51 | 🟢 Normal | -0.050 |  |
| 2026-12-17 02:03:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.25 | 🟢 Normal | -0.051 |  |
| 2026-12-17 02:02:03 | Moragaswewa (Deduru Oya) | 1.87 | 🟢 Normal | -0.054 |  |
| 2026-12-17 01:05:14 | Thalgahagoda (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)