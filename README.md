# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_04:03:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,636 measurements** from **39** stations.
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
| 2026-12-17 04:03:07 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:03:05 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:03:05 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:58 | Giriulla (Maha Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:02:51 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-17 04:02:46 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:02:46 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:43 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-17 04:02:43 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:29 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:15 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.021 |  |
| 2026-12-17 04:01:42 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:01:37 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:01:20 | Moragaswewa (Deduru Oya) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-17 04:01:12 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.041 |  |
| 2026-12-17 04:00:43 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:00:09 | Glencourse (Kelani Ganga) | 10.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 03:38:08 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.017 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 03:12:07 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-17 04:02:43 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-17 04:00:09 | Glencourse (Kelani Ganga) | 10.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 03:02:24 | Manampitiya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 03:02:48 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-16 18:00:40 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:03:07 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:29 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-17 00:06:55 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:05:46 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-17 03:05:32 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:46 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-17 03:02:10 | Padiyathalawa (Maduru Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 03:09:38 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:03:05 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 03:06:33 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:03:49 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:02:43 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:01:42 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 04:01:37 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 03:01:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 03:02:00 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.003 |  |
| 2026-12-17 03:14:36 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | -0.005 |  |
| 2026-12-17 04:02:46 | Horowpothana (Yan Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-17 03:05:38 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:00:43 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:03:05 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:02:58 | Giriulla (Maha Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-17 04:02:51 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-17 03:38:08 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | -0.017 |  |
| 2026-12-17 04:01:20 | Moragaswewa (Deduru Oya) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-17 04:02:15 | Rathnapura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.021 |  |
| 2026-12-17 03:03:40 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.025 |  |
| 2026-12-17 03:08:57 | Panadugama (Nilwala Ganga) | 3.72 | 🟢 Normal | -0.030 |  |
| 2026-12-17 03:10:16 | Baddegama (Gin Ganga) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-17 03:01:37 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.031 |  |
| 2026-12-17 03:03:44 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.040 |  |
| 2026-12-17 04:01:12 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.041 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)