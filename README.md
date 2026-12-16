# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_20:13:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,380 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 20:13:17 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.009 |  |
| 2026-12-16 20:11:45 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:11:38 | Putupaula (Kalu Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:08:52 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:08:47 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | -0.026 |  |
| 2026-12-16 20:08:07 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:07:01 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:05:46 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | -0.020 |  |
| 2026-12-16 20:05:30 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:04:33 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:04:13 | Panadugama (Nilwala Ganga) | 3.89 | 🟢 Normal | -0.030 |  |
| 2026-12-16 20:04:09 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:03:54 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | -0.019 |  |
| 2026-12-16 20:03:53 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:03:48 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:03:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | -0.011 |  |
| 2026-12-16 20:03:43 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.061 |  |
| 2026-12-16 20:03:42 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.206 |  |
| 2026-12-16 20:03:35 | Manampitiya (Mahaweli Ganga) | 2.70 | 🟢 Normal | -0.038 |  |
| 2026-12-16 20:03:15 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:03:02 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:02:56 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:02:55 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:02:46 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:02:41 | Thanamalwila (Kirindi Oya) | 0.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 20:02:36 | Dunamale (Aththanagalu Oya) | 2.23 | 🟢 Normal | -0.030 |  |
| 2026-12-16 20:02:11 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:52 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:50 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | -0.060 |  |
| 2026-12-16 20:01:38 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-16 20:01:25 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:24 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:01:16 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.031 |  |
| 2026-12-16 20:01:12 | Moragaswewa (Deduru Oya) | 2.20 | 🟢 Normal | -0.030 |  |
| 2026-12-16 20:01:07 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:06 | Peradeniya (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.022 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 20:01:06 | Peradeniya (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-16 20:02:41 | Thanamalwila (Kirindi Oya) | 0.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 18:00:40 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:07 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:52 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:07:01 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:05:46 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:02:11 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:02:46 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:08:52 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:02:56 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:03:53 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:05:30 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:04:09 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:03:49 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:11:45 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:01:25 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:03:02 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-16 20:13:17 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.009 |  |
| 2026-12-16 20:04:33 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:03:48 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:08:07 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:03:15 | Pitabeddara (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:01:24 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:02:55 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:11:38 | Putupaula (Kalu Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 20:03:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | -0.011 |  |
| 2026-12-16 20:03:54 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | -0.019 |  |
| 2026-12-16 20:01:38 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-16 20:05:46 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | -0.020 |  |
| 2026-12-16 20:08:47 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | -0.026 |  |
| 2026-12-16 20:04:13 | Panadugama (Nilwala Ganga) | 3.89 | 🟢 Normal | -0.030 |  |
| 2026-12-16 20:02:36 | Dunamale (Aththanagalu Oya) | 2.23 | 🟢 Normal | -0.030 |  |
| 2026-12-16 20:01:12 | Moragaswewa (Deduru Oya) | 2.20 | 🟢 Normal | -0.030 |  |
| 2026-12-16 20:01:16 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.031 |  |
| 2026-12-16 20:03:35 | Manampitiya (Mahaweli Ganga) | 2.70 | 🟢 Normal | -0.038 |  |
| 2026-12-16 20:01:50 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | -0.060 |  |
| 2026-12-16 20:03:43 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.061 |  |
| 2026-12-16 20:03:42 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.206 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)