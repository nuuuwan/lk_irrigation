# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_07:21:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,338 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 07:21:15 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.008 |  |
| 2026-12-02 07:18:52 | Magura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.027 |  |
| 2026-12-02 07:17:56 | Rathnapura (Kalu Ganga) | 2.35 | 🟢 Normal | -0.157 |  |
| 2026-12-02 07:16:06 | Panadugama (Nilwala Ganga) | 4.18 | 🟢 Normal | -0.012 |  |
| 2026-12-02 07:16:00 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-02 07:15:49 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:12:55 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:12:53 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | 0.877 | 🔺 Rising |
| 2026-12-02 07:10:59 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | -0.009 |  |
| 2026-12-02 07:08:42 | Manampitiya (Mahaweli Ganga) | 1.44 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-02 07:07:16 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:06:37 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-02 07:06:33 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-02 07:06:30 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | -0.029 |  |
| 2026-12-02 07:06:26 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:47 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:38 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:30 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:25 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:04:25 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 07:03:56 | Weraganthota (Mahaweli Ganga) | -1.96 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 07:03:54 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:03:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:03:31 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 07:03:12 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-02 07:02:33 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-02 07:02:29 | Glencourse (Kelani Ganga) | 9.74 | 🟢 Normal | -0.030 |  |
| 2026-12-02 07:02:24 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.396 | 🔺 Rising |
| 2026-12-02 07:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | -0.309 |  |
| 2026-12-02 07:01:58 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 07:01:56 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-02 07:01:52 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2026-12-02 07:01:42 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-02 07:01:29 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 07:00:24 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.041 |  |
| 2026-12-02 07:00:15 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-02 07:00:06 | Pitabeddara (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-02 07:00:06 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 07:12:53 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | 0.877 | 🔺 Rising |
| 2026-12-02 07:02:24 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.396 | 🔺 Rising |
| 2026-12-02 07:00:06 | Pitabeddara (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-02 07:03:12 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-02 07:01:58 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-02 07:08:42 | Manampitiya (Mahaweli Ganga) | 1.44 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-02 07:06:37 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-02 07:00:15 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-02 07:01:56 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-02 07:03:31 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 07:03:56 | Weraganthota (Mahaweli Ganga) | -1.96 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 07:06:33 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-02 07:01:29 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 07:04:25 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 06:01:15 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-02 07:00:06 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:25 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:12:55 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:03:54 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:47 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:05:38 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:03:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:15:49 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:07:16 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:06:26 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-02 06:04:06 | Thalgahagoda (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 07:21:15 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.008 |  |
| 2026-12-02 07:10:59 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | -0.009 |  |
| 2026-12-02 07:02:33 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-02 07:01:42 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-02 07:01:52 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2026-12-02 07:16:06 | Panadugama (Nilwala Ganga) | 4.18 | 🟢 Normal | -0.012 |  |
| 2026-12-02 07:16:00 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-02 07:18:52 | Magura (Kalu Ganga) | 1.91 | 🟢 Normal | -0.027 |  |
| 2026-12-02 07:06:30 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | -0.029 |  |
| 2026-12-02 07:02:29 | Glencourse (Kelani Ganga) | 9.74 | 🟢 Normal | -0.030 |  |
| 2026-12-02 07:00:24 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.041 |  |
| 2026-12-02 07:17:56 | Rathnapura (Kalu Ganga) | 2.35 | 🟢 Normal | -0.157 |  |
| 2026-12-02 07:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | -0.309 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)