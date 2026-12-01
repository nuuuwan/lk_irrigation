# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_01:33:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,120 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 01:33:47 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:15:39 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-02 01:13:29 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | -0.018 |  |
| 2026-12-02 01:11:04 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | -0.021 |  |
| 2026-12-02 01:09:28 | Magura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.019 |  |
| 2026-12-02 01:09:27 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | -0.011 |  |
| 2026-12-02 01:08:40 | Horowpothana (Yan Oya) | 1.92 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-02 01:07:02 | Hanwella (Kelani Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:06:44 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:06:25 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:05:21 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-02 01:04:37 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:04:13 | Moraketiya (Walawe Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:04:01 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-02 01:03:53 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:03:47 | Urawa (Nilwala Ganga) | 1.52 | 🟢 Normal | -0.062 |  |
| 2026-12-02 01:03:44 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:03:43 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:03:37 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.013 |  |
| 2026-12-02 01:03:35 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.030 |  |
| 2026-12-02 01:03:00 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.20 | 🟢 Normal | -0.036 |  |
| 2026-12-02 01:02:24 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 01:01:42 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-02 01:01:24 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-02 01:01:24 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | -0.020 |  |
| 2026-12-02 01:00:43 | Nakkala (Kumbukkan Oya) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-02 00:59:50 | Thalgahagoda (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:59:25 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 23:08:40 | Rathnapura (Kalu Ganga) | 1.78 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-02 01:02:24 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 01:08:40 | Horowpothana (Yan Oya) | 1.92 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-02 01:01:24 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-02 01:03:53 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:04:37 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:06:25 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 01:03:44 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:00:16 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:03:00 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 22:37:18 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:07:02 | Hanwella (Kelani Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:59:25 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:04:13 | Moraketiya (Walawe Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:01:52 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:06:44 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:03:43 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:33:47 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:05:35 | Manampitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:59:50 | Thalgahagoda (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-02 00:02:09 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-02 01:05:21 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-02 01:00:43 | Nakkala (Kumbukkan Oya) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-02 01:04:01 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-02 01:09:27 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | -0.011 |  |
| 2026-12-02 01:03:37 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.013 |  |
| 2026-12-02 01:13:29 | Baddegama (Gin Ganga) | 1.46 | 🟢 Normal | -0.018 |  |
| 2026-12-02 01:09:28 | Magura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.019 |  |
| 2026-12-02 01:01:42 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-02 01:01:24 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | -0.020 |  |
| 2026-12-02 01:11:04 | Panadugama (Nilwala Ganga) | 4.30 | 🟢 Normal | -0.021 |  |
| 2026-12-02 01:15:39 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-02 01:03:35 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.030 |  |
| 2026-12-02 01:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.20 | 🟢 Normal | -0.036 |  |
| 2026-12-02 00:05:05 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.054 |  |
| 2026-12-02 01:03:47 | Urawa (Nilwala Ganga) | 1.52 | 🟢 Normal | -0.062 |  |

## River Water Level Charts by Station

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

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

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)