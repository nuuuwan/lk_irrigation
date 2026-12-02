# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_06:28:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,299 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 06:28:01 | Panadugama (Nilwala Ganga) | 4.19 | 🟢 Normal | -0.015 |  |
| 2026-12-02 06:19:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.015 |  |
| 2026-12-02 06:15:39 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.026 |  |
| 2026-12-02 06:12:48 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.046 |  |
| 2026-12-02 06:10:22 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-02 06:10:01 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:07:34 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:07:07 | Horowpothana (Yan Oya) | 1.98 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 06:07:03 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:06:47 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-02 06:06:02 | Weraganthota (Mahaweli Ganga) | -1.98 | 🟢 Normal | 0.003 |  |
| 2026-12-02 06:05:51 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 06:05:33 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | -0.010 |  |
| 2026-12-02 06:05:03 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.029 |  |
| 2026-12-02 06:04:56 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-02 06:04:40 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:04:06 | Thalgahagoda (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:04:05 | Manampitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-02 06:04:01 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:03:42 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-02 06:03:42 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:03:37 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:03:28 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-02 06:03:20 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.111 |  |
| 2026-12-02 06:03:13 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:22 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:20 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-02 06:02:20 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | -0.078 |  |
| 2026-12-02 06:02:18 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:17 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:05 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:01:45 | Siyambalanduwa (Heda Oya) | 0.72 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 06:01:34 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:01:22 | Ellagawa (Kalu Ganga) | 5.25 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-02 06:01:16 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | -0.134 |  |
| 2026-12-02 06:01:15 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-02 06:01:10 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.054 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 06:01:22 | Ellagawa (Kalu Ganga) | 5.25 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-02 06:04:05 | Manampitiya (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-02 06:01:45 | Siyambalanduwa (Heda Oya) | 0.72 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 06:06:47 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-02 06:10:22 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-02 06:05:51 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 06:07:07 | Horowpothana (Yan Oya) | 1.98 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-02 06:01:15 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-02 06:06:02 | Weraganthota (Mahaweli Ganga) | -1.98 | 🟢 Normal | 0.003 |  |
| 2026-12-02 06:02:05 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:07:34 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:22 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:17 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:03:13 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:03:42 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:04:40 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:10:01 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:02:18 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:01:34 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:04:01 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:07:03 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:04:06 | Thalgahagoda (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:03:28 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-02 06:02:20 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-02 06:05:33 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:00:27 | Padiyathalawa (Maduru Oya) | 0.38 | 🟢 Normal | -0.011 |  |
| 2026-12-02 06:28:01 | Panadugama (Nilwala Ganga) | 4.19 | 🟢 Normal | -0.015 |  |
| 2026-12-02 06:19:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.015 |  |
| 2026-12-02 06:03:42 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-02 06:15:39 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.026 |  |
| 2026-12-02 06:05:03 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.029 |  |
| 2026-12-02 06:04:56 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.030 |  |
| 2026-12-02 06:12:48 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.046 |  |
| 2026-12-02 06:01:10 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.054 |  |
| 2026-12-02 06:02:20 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | -0.078 |  |
| 2026-12-02 06:03:20 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.111 |  |
| 2026-12-02 06:01:16 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | -0.134 |  |

## River Water Level Charts by Station

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)