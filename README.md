# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_15:03:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,029 measurements** from **39** stations.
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
| 2026-12-27 15:03:13 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:03:12 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-27 15:02:59 | Pitabeddara (Nilwala Ganga) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:56 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:52 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 15:02:42 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | -0.091 |  |
| 2026-12-27 15:02:31 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:25 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.201 |  |
| 2026-12-27 15:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | -0.160 |  |
| 2026-12-27 15:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:11 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-27 15:01:54 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:01:53 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-27 15:01:47 | Manampitiya (Mahaweli Ganga) | 2.70 | 🟢 Normal | -0.152 |  |
| 2026-12-27 15:01:39 | Weraganthota (Mahaweli Ganga) | -1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-27 15:01:39 | Ellagawa (Kalu Ganga) | 4.99 | 🟢 Normal | -0.020 |  |
| 2026-12-27 15:01:27 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:01:17 | Thanthirimale (Malwathu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:36:27 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | -0.091 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 14:01:31 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-27 14:08:24 | Putupaula (Kalu Ganga) | 0.58 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-27 15:02:11 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-27 15:02:52 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 15:01:54 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:03:13 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:00:39 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 13:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:11 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:31 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:10:21 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:59 | Pitabeddara (Nilwala Ganga) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:02:56 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:03:51 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:01:27 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:03:48 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:05:30 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:07:21 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-27 15:01:17 | Thanthirimale (Malwathu Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:08:40 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:06:15 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:02:53 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 14:13:36 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.008 |  |
| 2026-12-27 14:03:21 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-27 13:00:15 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 14:00:47 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-27 15:01:53 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-27 15:03:12 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-27 15:01:39 | Weraganthota (Mahaweli Ganga) | -1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-27 15:01:39 | Ellagawa (Kalu Ganga) | 4.99 | 🟢 Normal | -0.020 |  |
| 2026-12-27 14:03:06 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.021 |  |
| 2026-12-27 14:25:28 | Panadugama (Nilwala Ganga) | 3.44 | 🟢 Normal | -0.031 |  |
| 2026-12-27 14:02:57 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | -0.034 |  |
| 2026-12-27 14:10:05 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | -0.035 |  |
| 2026-12-27 14:01:53 | Baddegama (Gin Ganga) | 1.53 | 🟢 Normal | -0.040 |  |
| 2026-12-27 15:02:42 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | -0.091 |  |
| 2026-12-27 15:01:47 | Manampitiya (Mahaweli Ganga) | 2.70 | 🟢 Normal | -0.152 |  |
| 2026-12-27 15:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | -0.160 |  |
| 2026-12-27 15:02:25 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.201 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)