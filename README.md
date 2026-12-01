# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_22:29:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,017 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 22:29:28 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-01 22:26:15 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:16:02 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | -0.017 |  |
| 2026-12-01 22:12:15 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:10:17 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-01 22:09:52 | Panadugama (Nilwala Ganga) | 4.37 | 🟢 Normal | -0.012 |  |
| 2026-12-01 22:09:23 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | -0.012 |  |
| 2026-12-01 22:09:11 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.009 |  |
| 2026-12-01 22:07:49 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | -0.018 |  |
| 2026-12-01 22:07:28 | Badalgama (Maha Oya) | 2.66 | 🟢 Normal | -0.009 |  |
| 2026-12-01 22:07:16 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-01 22:07:13 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.157 |  |
| 2026-12-01 22:06:21 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.030 |  |
| 2026-12-01 22:06:20 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:04:37 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | -0.010 |  |
| 2026-12-01 22:04:07 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | -0.011 |  |
| 2026-12-01 22:04:05 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:52 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-01 22:03:47 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:37 | Thawalama (Gin Ganga) | 2.32 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-01 22:03:17 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-01 22:03:14 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:12 | Thalgahagoda (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:11 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:02:45 | Peradeniya (Mahaweli Ganga) | 2.44 | 🟢 Normal | -0.020 |  |
| 2026-12-01 22:02:37 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.011 |  |
| 2026-12-01 22:02:08 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:01:32 | Thaldena (Mahaweli Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-01 22:00:54 | Horowpothana (Yan Oya) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:00:43 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:00:30 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:53:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.25 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 21:07:35 | Urawa (Nilwala Ganga) | 1.26 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-01 22:07:16 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-01 22:10:17 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-01 22:03:37 | Thawalama (Gin Ganga) | 2.32 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-01 22:03:52 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-01 22:29:28 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:00:30 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:26:15 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 21:00:39 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:00:54 | Horowpothana (Yan Oya) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:12:15 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:11 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:00:43 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:47 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:02:08 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:04:05 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:06:20 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:12 | Thalgahagoda (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:03:14 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:09:11 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.009 |  |
| 2026-12-01 22:07:28 | Badalgama (Maha Oya) | 2.66 | 🟢 Normal | -0.009 |  |
| 2026-12-01 22:04:37 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:03:17 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 22:01:32 | Thaldena (Mahaweli Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-01 21:06:19 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-01 22:02:37 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.011 |  |
| 2026-12-01 22:04:07 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | -0.011 |  |
| 2026-12-01 21:53:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.25 | 🟢 Normal | -0.011 |  |
| 2026-12-01 22:09:52 | Panadugama (Nilwala Ganga) | 4.37 | 🟢 Normal | -0.012 |  |
| 2026-12-01 22:09:23 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | -0.012 |  |
| 2026-12-01 22:16:02 | Baddegama (Gin Ganga) | 1.50 | 🟢 Normal | -0.017 |  |
| 2026-12-01 22:07:49 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | -0.018 |  |
| 2026-12-01 22:03:17 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-01 22:02:45 | Peradeniya (Mahaweli Ganga) | 2.44 | 🟢 Normal | -0.020 |  |
| 2026-12-01 22:06:21 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.030 |  |
| 2026-12-01 22:07:13 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.157 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)