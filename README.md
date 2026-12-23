# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_18:05:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,575 measurements** from **39** stations.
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
| 2026-12-23 18:05:17 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:13 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:10 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.059 |  |
| 2026-12-23 18:04:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:06 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:54 | Ellagawa (Kalu Ganga) | 4.46 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:44 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.049 |  |
| 2026-12-23 18:03:28 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.030 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:05 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-23 18:02:59 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 18:02:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-23 18:02:56 | Kithulgala (Kelani Ganga) | 1.64 | 🟢 Normal | -0.069 |  |
| 2026-12-23 18:02:55 | Glencourse (Kelani Ganga) | 9.08 | 🟢 Normal | -0.055 |  |
| 2026-12-23 18:02:44 | Baddegama (Gin Ganga) | 1.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 18:02:43 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.010 |  |
| 2026-12-23 18:02:37 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:22 | Hanwella (Kelani Ganga) | 0.93 | 🟢 Normal | -0.021 |  |
| 2026-12-23 18:02:16 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:07 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:04 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:01:44 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.065 |  |
| 2026-12-23 18:01:43 | Magura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-23 18:01:37 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:01:27 | Manampitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:00:19 | Nakkala (Kumbukkan Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:00:09 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-23 17:59:13 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 18:01:43 | Magura (Kalu Ganga) | 1.57 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-23 18:03:05 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-23 18:04:13 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 17:03:33 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-23 18:02:44 | Baddegama (Gin Ganga) | 1.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 18:02:59 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:00:19 | Nakkala (Kumbukkan Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:59:13 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:05:17 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:37 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:04:02 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:54 | Ellagawa (Kalu Ganga) | 4.46 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:01:35 | Padiyathalawa (Maduru Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:07 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:00:11 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:04 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:02:16 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:06 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:06:25 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:01:27 | Manampitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-23 16:06:13 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:16:15 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:01:37 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:07 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-23 17:14:28 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | -0.008 |  |
| 2026-12-23 18:02:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-23 18:00:09 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-23 18:02:43 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.010 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-23 18:02:22 | Hanwella (Kelani Ganga) | 0.93 | 🟢 Normal | -0.021 |  |
| 2026-12-23 17:06:37 | Peradeniya (Mahaweli Ganga) | 1.87 | 🟢 Normal | -0.028 |  |
| 2026-12-23 18:03:28 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.030 |  |
| 2026-12-23 18:03:44 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.049 |  |
| 2026-12-23 18:02:55 | Glencourse (Kelani Ganga) | 9.08 | 🟢 Normal | -0.055 |  |
| 2026-12-23 18:04:10 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.059 |  |
| 2026-12-23 18:01:44 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | -0.065 |  |
| 2026-12-23 18:02:56 | Kithulgala (Kelani Ganga) | 1.64 | 🟢 Normal | -0.069 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)