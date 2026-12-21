# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_13:34:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,589 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 13:34:37 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:23:10 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:18:32 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:18:30 | Magura (Kalu Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:16:46 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-21 13:11:43 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.009 |  |
| 2026-12-21 13:09:22 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.005 |  |
| 2026-12-21 13:09:18 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:08:22 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-21 13:08:14 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:07:58 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | -0.009 |  |
| 2026-12-21 13:07:15 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | -0.019 |  |
| 2026-12-21 13:07:11 | Thanthirimale (Malwathu Oya) | 1.53 | 🟢 Normal | -0.028 |  |
| 2026-12-21 13:07:04 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | -0.019 |  |
| 2026-12-21 13:06:01 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:04:35 | Rathnapura (Kalu Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:04:31 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:04:28 | Panadugama (Nilwala Ganga) | 3.19 | 🟢 Normal | -0.029 |  |
| 2026-12-21 13:04:12 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.240 |  |
| 2026-12-21 13:03:31 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:03:24 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:03:06 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:03:03 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-21 13:02:51 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:47 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:47 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:02:43 | Glencourse (Kelani Ganga) | 9.46 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-21 13:02:25 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:24 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:22 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-21 13:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-21 13:02:16 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-21 13:02:05 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.032 |  |
| 2026-12-21 13:01:52 | Nakkala (Kumbukkan Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:01:43 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:54 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:46 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:39 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:34 | Weraganthota (Mahaweli Ganga) | -1.48 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 13:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-21 13:02:43 | Glencourse (Kelani Ganga) | 9.46 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-21 13:02:22 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-21 13:03:03 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-21 13:16:46 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-21 13:08:22 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-21 13:23:10 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:01:52 | Nakkala (Kumbukkan Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:54 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:01:43 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:24 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:18:32 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:18:30 | Magura (Kalu Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:03:31 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:39 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:51 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:09:18 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:06:01 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:00:46 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:34:37 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:08:14 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:02:47 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-21 13:09:22 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.005 |  |
| 2026-12-21 13:11:43 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.009 |  |
| 2026-12-21 13:07:58 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | -0.009 |  |
| 2026-12-21 13:03:06 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:04:31 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:03:24 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:02:47 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:04:35 | Rathnapura (Kalu Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-21 13:02:16 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-21 13:07:15 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | -0.019 |  |
| 2026-12-21 13:07:04 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | -0.019 |  |
| 2026-12-21 13:00:34 | Weraganthota (Mahaweli Ganga) | -1.48 | 🟢 Normal | -0.020 |  |
| 2026-12-21 13:07:11 | Thanthirimale (Malwathu Oya) | 1.53 | 🟢 Normal | -0.028 |  |
| 2026-12-21 13:04:28 | Panadugama (Nilwala Ganga) | 3.19 | 🟢 Normal | -0.029 |  |
| 2026-12-21 13:02:05 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.032 |  |
| 2026-12-21 13:04:12 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.240 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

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

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)