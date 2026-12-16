# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_16:14:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,228 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 16:14:33 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:12:20 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.009 |  |
| 2026-12-16 16:10:22 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:08:03 | Pitabeddara (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:07:13 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:06:56 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:47 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:03 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 16:06:03 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.019 |  |
| 2026-12-16 16:04:43 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | 27.667 | 🔺 Rising |
| 2026-12-16 16:04:43 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:04:33 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:04:27 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:04:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.63 | 🟢 Normal | -0.083 |  |
| 2026-12-16 16:03:49 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:03:44 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-16 16:03:30 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:29 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:21 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:03:17 | Hanwella (Kelani Ganga) | 2.41 | 🟢 Normal | -0.070 |  |
| 2026-12-16 16:03:09 | Moragaswewa (Deduru Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:03:06 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:03 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:02 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:55 | Magura (Kalu Ganga) | 0.81 | 🟢 Normal | 27.667 | 🔺 Rising |
| 2026-12-16 16:02:51 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:51 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.051 |  |
| 2026-12-16 16:02:40 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:27 | Thanthirimale (Malwathu Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:21 | Baddegama (Gin Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-16 16:02:18 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:02:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:15 | Panadugama (Nilwala Ganga) | 4.09 | 🟢 Normal | -0.063 |  |
| 2026-12-16 16:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-16 16:01:36 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.111 |  |
| 2026-12-16 16:01:33 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.108 |  |
| 2026-12-16 16:01:31 | Manampitiya (Mahaweli Ganga) | 2.86 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:01:09 | Weraganthota (Mahaweli Ganga) | -0.55 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-16 16:00:09 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 16:04:43 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | 27.667 | 🔺 Rising |
| 2026-12-16 16:01:09 | Weraganthota (Mahaweli Ganga) | -0.55 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-16 16:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-16 16:06:03 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 16:03:44 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-16 16:02:18 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:04:43 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:03:06 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:30 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:56 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:29 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:03 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:47 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:51 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:02 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:14:33 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:12:20 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.009 |  |
| 2026-12-16 16:07:13 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:03:21 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:08:03 | Pitabeddara (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-16 15:03:27 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:00:09 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:03:49 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:27 | Thanthirimale (Malwathu Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:40 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:06:03 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.019 |  |
| 2026-12-16 16:01:31 | Manampitiya (Mahaweli Ganga) | 2.86 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:04:27 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:04:33 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:10:22 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:03:09 | Moragaswewa (Deduru Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:02:51 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.051 |  |
| 2026-12-16 16:02:21 | Baddegama (Gin Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-16 16:02:15 | Panadugama (Nilwala Ganga) | 4.09 | 🟢 Normal | -0.063 |  |
| 2026-12-16 16:03:17 | Hanwella (Kelani Ganga) | 2.41 | 🟢 Normal | -0.070 |  |
| 2026-12-16 16:04:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.63 | 🟢 Normal | -0.083 |  |
| 2026-12-16 16:01:33 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.108 |  |
| 2026-12-16 16:01:36 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.111 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)