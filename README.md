# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_08:26:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,380 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 08:26:25 | Urawa (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.017 |  |
| 2026-12-02 08:23:07 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:12:51 | Pitabeddara (Nilwala Ganga) | 1.39 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-02 08:10:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 76.364 | 🔺 Rising |
| 2026-12-02 08:09:33 | Putupaula (Kalu Ganga) | 0.00 | 🟢 Normal | 76.364 | 🔺 Rising |
| 2026-12-02 08:08:08 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.015 |  |
| 2026-12-02 08:07:52 | Manampitiya (Mahaweli Ganga) | 1.47 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 08:07:38 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | -0.010 |  |
| 2026-12-02 08:07:32 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | -0.026 |  |
| 2026-12-02 08:07:22 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.049 |  |
| 2026-12-02 08:06:51 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-02 08:06:42 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | -87.805 |  |
| 2026-12-02 08:06:20 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:06:01 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:06:01 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -87.805 |  |
| 2026-12-02 08:06:00 | Glencourse (Kelani Ganga) | 9.70 | 🟢 Normal | -0.038 |  |
| 2026-12-02 08:05:34 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:05:26 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 08:05:09 | Thawalama (Gin Ganga) | 2.01 | 🟢 Normal | -0.041 |  |
| 2026-12-02 08:04:58 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:04:49 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-02 08:04:42 | Panadugama (Nilwala Ganga) | 4.17 | 🟢 Normal | -0.012 |  |
| 2026-12-02 08:04:05 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.005 |  |
| 2026-12-02 08:03:58 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:03:51 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:03:25 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:03:04 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.054 |  |
| 2026-12-02 08:02:56 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:02:54 | Horowpothana (Yan Oya) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 08:02:46 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-02 08:02:31 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 08:02:13 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.201 |  |
| 2026-12-02 08:01:57 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.373 |  |
| 2026-12-02 08:01:49 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-02 08:01:37 | Giriulla (Maha Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-02 08:01:28 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:01:24 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 08:00:59 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 08:00:54 | Weraganthota (Mahaweli Ganga) | -2.00 | 🟢 Normal | -0.042 |  |
| 2026-12-02 08:00:36 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 08:10:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 76.364 | 🔺 Rising |
| 2026-12-02 08:04:49 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-02 08:02:31 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 08:01:49 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-02 08:07:52 | Manampitiya (Mahaweli Ganga) | 1.47 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 08:12:51 | Pitabeddara (Nilwala Ganga) | 1.39 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-02 08:00:36 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 08:05:26 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 08:00:59 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 08:02:54 | Horowpothana (Yan Oya) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 08:01:24 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 08:04:05 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.005 |  |
| 2026-12-02 08:01:28 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:02:13 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:04:58 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:06:20 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:06:01 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:03:25 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:03:51 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:03:58 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:05:34 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:23:07 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:02:56 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-02 08:07:38 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | -0.010 |  |
| 2026-12-02 08:01:37 | Giriulla (Maha Oya) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-02 08:06:51 | Galgamuwa (Mee Oya) | 0.26 | 🟢 Normal | -0.011 |  |
| 2026-12-02 08:04:42 | Panadugama (Nilwala Ganga) | 4.17 | 🟢 Normal | -0.012 |  |
| 2026-12-02 08:08:08 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.015 |  |
| 2026-12-02 08:26:25 | Urawa (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.017 |  |
| 2026-12-02 08:02:46 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-02 08:07:32 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | -0.026 |  |
| 2026-12-02 08:06:00 | Glencourse (Kelani Ganga) | 9.70 | 🟢 Normal | -0.038 |  |
| 2026-12-02 08:05:09 | Thawalama (Gin Ganga) | 2.01 | 🟢 Normal | -0.041 |  |
| 2026-12-02 08:00:54 | Weraganthota (Mahaweli Ganga) | -2.00 | 🟢 Normal | -0.042 |  |
| 2026-12-02 08:07:22 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.049 |  |
| 2026-12-02 08:03:04 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.054 |  |
| 2026-12-02 08:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.201 |  |
| 2026-12-02 08:01:57 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.373 |  |
| 2026-12-02 08:06:42 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | -87.805 |  |

## River Water Level Charts by Station

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)