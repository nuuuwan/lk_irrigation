# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_12:13:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,535 measurements** from **39** stations.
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
| 2026-12-02 12:13:37 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:09:44 | Magura (Kalu Ganga) | 1.81 | 🟢 Normal | -0.018 |  |
| 2026-12-02 12:08:46 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.043 |  |
| 2026-12-02 12:08:20 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:07:43 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:06:48 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.059 |  |
| 2026-12-02 12:06:48 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:06:45 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:06:23 | Peradeniya (Mahaweli Ganga) | 2.78 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 12:06:13 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:05:30 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.070 |  |
| 2026-12-02 12:05:26 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 12:05:14 | Badalgama (Maha Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:05:10 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:04:43 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:04:32 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:03:58 | Manampitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 12:03:57 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:03:46 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:03:42 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.050 |  |
| 2026-12-02 12:03:38 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-02 12:03:35 | Glencourse (Kelani Ganga) | 9.65 | 🟢 Normal | -0.021 |  |
| 2026-12-02 12:03:18 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:03:09 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 12:02:55 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:02:49 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:45 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.032 |  |
| 2026-12-02 12:02:44 | Weraganthota (Mahaweli Ganga) | -1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 12:02:30 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:21 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:09 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:02 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:01 | Giriulla (Maha Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:01:42 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:01:38 | Horowpothana (Yan Oya) | 2.09 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 12:01:34 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 12:01:22 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 12:02:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 12:06:23 | Peradeniya (Mahaweli Ganga) | 2.78 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 12:01:34 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 12:03:09 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 12:01:38 | Horowpothana (Yan Oya) | 2.09 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 12:01:22 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 12:03:58 | Manampitiya (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 12:05:26 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 12:02:09 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:44 | Weraganthota (Mahaweli Ganga) | -1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:02 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:26 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:01 | Giriulla (Maha Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:03:57 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:06:48 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:07:43 | Panadugama (Nilwala Ganga) | 4.15 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:49 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:05:14 | Badalgama (Maha Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:03:46 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:04:32 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:21 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:05:10 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 12:02:55 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:06:13 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:06:45 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:01:42 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:02:30 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-02 12:09:44 | Magura (Kalu Ganga) | 1.81 | 🟢 Normal | -0.018 |  |
| 2026-12-02 12:04:43 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:03:18 | Hanwella (Kelani Ganga) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:08:20 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:13:37 | Pitabeddara (Nilwala Ganga) | 1.34 | 🟢 Normal | -0.020 |  |
| 2026-12-02 12:03:38 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-02 12:03:35 | Glencourse (Kelani Ganga) | 9.65 | 🟢 Normal | -0.021 |  |
| 2026-12-02 12:02:45 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.032 |  |
| 2026-12-02 12:08:46 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.043 |  |
| 2026-12-02 12:03:42 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.050 |  |
| 2026-12-02 12:06:48 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | -0.059 |  |
| 2026-12-02 12:05:30 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.070 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)