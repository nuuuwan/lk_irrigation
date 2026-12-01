# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_04:04:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,206 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 04:04:52 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:04:30 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:04:28 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.038 |  |
| 2026-12-02 04:04:16 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-02 04:04:12 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:04:01 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | -0.030 |  |
| 2026-12-02 04:03:32 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-02 04:03:31 | Thalgahagoda (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-02 04:03:27 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:02:45 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:02:36 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | -6.353 |  |
| 2026-12-02 04:02:19 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -6.353 |  |
| 2026-12-02 04:02:06 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 04:02:00 | Yaka Wewa (Ma Oya) | 0.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 04:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.276 |  |
| 2026-12-02 04:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-02 04:01:20 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:01:19 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:01:15 | Ellagawa (Kalu Ganga) | 5.05 | 🟢 Normal | -0.010 |  |
| 2026-12-02 04:01:15 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:48:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.16 | 🟢 Normal | -0.276 |  |
| 2026-12-02 03:29:40 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.023 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 03:02:52 | Rathnapura (Kalu Ganga) | 2.70 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-02 04:04:16 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-02 03:04:13 | Baddegama (Gin Ganga) | 1.59 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-02 04:03:32 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-02 03:03:07 | Manampitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 03:07:03 | Hanwella (Kelani Ganga) | 1.57 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-02 04:02:00 | Yaka Wewa (Ma Oya) | 0.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 01:01:24 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-02 04:02:06 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 03:03:33 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 03:01:37 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-02 03:13:59 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:04:12 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:01:15 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:02:45 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:15:10 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:03:27 | Padiyathalawa (Maduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:04:30 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:01:20 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:02:41 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:04:52 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:07:07 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-02 03:22:01 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:01:19 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-02 04:01:15 | Ellagawa (Kalu Ganga) | 5.05 | 🟢 Normal | -0.010 |  |
| 2026-12-02 04:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-02 02:13:13 | Magura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.019 |  |
| 2026-12-02 04:03:31 | Thalgahagoda (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-02 03:29:40 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.023 |  |
| 2026-12-02 04:04:01 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | -0.030 |  |
| 2026-12-02 03:08:09 | Panadugama (Nilwala Ganga) | 4.26 | 🟢 Normal | -0.030 |  |
| 2026-12-02 03:11:20 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.032 |  |
| 2026-12-02 04:04:28 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.038 |  |
| 2026-12-02 03:06:54 | Urawa (Nilwala Ganga) | 1.38 | 🟢 Normal | -0.110 |  |
| 2026-12-02 04:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.276 |  |
| 2026-12-02 04:02:36 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | -6.353 |  |

## River Water Level Charts by Station

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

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

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)