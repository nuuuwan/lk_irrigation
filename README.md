# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_17:20:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,730 measurements** from **39** stations.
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
| 2026-12-02 17:20:36 | Horowpothana (Yan Oya) | 3.92 | 🟢 Normal | 1.039 | 🔺 Rising |
| 2026-12-02 17:12:48 | Magura (Kalu Ganga) | 3.89 | 🟢 Normal | 0.583 | 🔺 Rising |
| 2026-12-02 17:12:07 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:11:21 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 17:08:25 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | 0.394 | 🔺 Rising |
| 2026-12-02 17:08:12 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 17:07:19 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 17:06:46 | Nakkala (Kumbukkan Oya) | 1.02 | 🟢 Normal | -0.018 |  |
| 2026-12-02 17:06:43 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-02 17:06:23 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-02 17:06:09 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:06:02 | Panadugama (Nilwala Ganga) | 4.34 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 17:05:51 | Rathnapura (Kalu Ganga) | 2.04 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-02 17:05:14 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 17:05:07 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:05:06 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.05 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 17:04:21 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:04:20 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 17:04:02 | Manampitiya (Mahaweli Ganga) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 17:03:53 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-02 17:03:49 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.402 | 🔺 Rising |
| 2026-12-02 17:03:45 | Peradeniya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 17:03:21 | Norwood (Kelani Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-02 17:03:17 | Yaka Wewa (Ma Oya) | 0.80 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 17:03:01 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-02 17:02:46 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:02:46 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:02:33 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-02 17:02:18 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 17:02:12 | Pitabeddara (Nilwala Ganga) | 1.94 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-02 17:02:03 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-02 17:01:46 | Thanthirimale (Malwathu Oya) | 1.54 | 🟢 Normal | -0.031 |  |
| 2026-12-02 17:01:40 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:01:14 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:01:06 | Weraganthota (Mahaweli Ganga) | -1.95 | 🟢 Normal | -0.032 |  |
| 2026-12-02 17:00:46 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:00:38 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 17:20:36 | Horowpothana (Yan Oya) | 3.92 | 🟢 Normal | 1.039 | 🔺 Rising |
| 2026-12-02 16:16:59 | Urawa (Nilwala Ganga) | 2.26 | 🟢 Normal | 0.616 | 🔺 Rising |
| 2026-12-02 17:12:48 | Magura (Kalu Ganga) | 3.89 | 🟢 Normal | 0.583 | 🔺 Rising |
| 2026-12-02 17:03:49 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.402 | 🔺 Rising |
| 2026-12-02 17:08:25 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | 0.394 | 🔺 Rising |
| 2026-12-02 17:05:51 | Rathnapura (Kalu Ganga) | 2.04 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-02 17:06:43 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-02 17:02:03 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-02 17:06:23 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-02 17:03:01 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-02 17:11:21 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 17:06:02 | Panadugama (Nilwala Ganga) | 4.34 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 17:02:33 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-02 17:02:12 | Pitabeddara (Nilwala Ganga) | 1.94 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-02 17:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.05 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 17:03:53 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-02 17:05:14 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 17:03:17 | Yaka Wewa (Ma Oya) | 0.80 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 17:08:12 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 17:04:20 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 17:03:45 | Peradeniya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 17:07:19 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 17:02:18 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 17:04:02 | Manampitiya (Mahaweli Ganga) | 1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 17:02:46 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:00:38 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:00:46 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:05:07 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:05:06 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:01:40 | Siyambalanduwa (Heda Oya) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:12:07 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:02:46 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:06:09 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:01:14 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:04:21 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 17:06:46 | Nakkala (Kumbukkan Oya) | 1.02 | 🟢 Normal | -0.018 |  |
| 2026-12-02 17:03:21 | Norwood (Kelani Ganga) | 1.24 | 🟢 Normal | -0.020 |  |
| 2026-12-02 17:01:46 | Thanthirimale (Malwathu Oya) | 1.54 | 🟢 Normal | -0.031 |  |
| 2026-12-02 17:01:06 | Weraganthota (Mahaweli Ganga) | -1.95 | 🟢 Normal | -0.032 |  |

## River Water Level Charts by Station

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)