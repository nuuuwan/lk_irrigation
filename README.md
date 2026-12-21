# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_16:03:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,685 measurements** from **39** stations.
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
| 2026-12-21 16:03:20 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:03:13 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:02:56 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.040 |  |
| 2026-12-21 16:02:47 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:02:29 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.031 |  |
| 2026-12-21 16:02:25 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:02:08 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-21 16:01:55 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:54 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 16:01:47 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:26 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-21 16:01:26 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:01:22 | Nakkala (Kumbukkan Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:00:20 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 16:01:26 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-21 16:00:20 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 16:01:54 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 16:02:47 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 16:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 15:02:52 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:55 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:41 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:02:25 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:08:39 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:06:10 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:01:24 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:04:03 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:03:25 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:01:47 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:03:07 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:03:13 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-21 16:02:25 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:06:00 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:00:52 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:11:25 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:04:01 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 15:09:22 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:03:20 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:01:26 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-21 15:00:06 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.010 |  |
| 2026-12-21 15:08:45 | Baddegama (Gin Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-21 15:05:10 | Panadugama (Nilwala Ganga) | 3.16 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:01:22 | Nakkala (Kumbukkan Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-21 16:02:08 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-21 15:10:57 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | -0.012 |  |
| 2026-12-21 15:03:54 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.030 |  |
| 2026-12-21 16:02:29 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.031 |  |
| 2026-12-21 15:03:40 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.039 |  |
| 2026-12-21 16:02:56 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.040 |  |
| 2026-12-21 15:03:04 | Thanthirimale (Malwathu Oya) | 1.46 | 🟢 Normal | -0.049 |  |
| 2026-12-21 15:00:32 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | -0.053 |  |
| 2026-12-21 15:02:00 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.061 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)