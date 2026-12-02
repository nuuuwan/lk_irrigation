# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_18:09:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,768 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:23 | Urawa (Nilwala Ganga) | 2.28 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 18:08:13 | Horowpothana (Yan Oya) | 4.40 | 🟢 Normal | 0.605 | 🔺 Rising |
| 2026-12-02 18:07:51 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 18:06:47 | Holombuwa (Kelani Ganga) | 1.24 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-02 18:06:33 | Pitabeddara (Nilwala Ganga) | 2.30 | 🟢 Normal | 0.336 | 🔺 Rising |
| 2026-12-02 18:06:29 | Baddegama (Gin Ganga) | 2.04 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-02 18:06:05 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 18:06:05 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 18:05:52 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-02 18:05:38 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:05:27 | Glencourse (Kelani Ganga) | 10.58 | 🟢 Normal | 0.541 | 🔺 Rising |
| 2026-12-02 18:04:58 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 18:04:35 | Norwood (Kelani Ganga) | 1.14 | 🟢 Normal | -0.098 |  |
| 2026-12-02 18:04:34 | Padiyathalawa (Maduru Oya) | 1.02 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-02 18:04:27 | Hanwella (Kelani Ganga) | 1.74 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 18:04:20 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | 0.401 | 🔺 Rising |
| 2026-12-02 18:04:02 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:58 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:36 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-02 18:03:23 | Nakkala (Kumbukkan Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:21 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:21 | Magura (Kalu Ganga) | 4.20 | 🟡 Alert | 0.368 | 🔺 Rising |
| 2026-12-02 18:03:15 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-02 18:03:05 | Kithulgala (Kelani Ganga) | 2.07 | 🟢 Normal | 0.219 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 18:02:41 | Yaka Wewa (Ma Oya) | 0.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 18:02:40 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-02 18:02:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.14 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-02 18:02:14 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:02:08 | Thawalama (Gin Ganga) | 2.69 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 18:02:01 | Nawalapitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 1.271 | 🔺 Rising |
| 2026-12-02 18:01:47 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 18:01:36 | Peradeniya (Mahaweli Ganga) | 2.84 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 18:01:17 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 18:00:17 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 18:00:14 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | 0.052 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 18:03:21 | Magura (Kalu Ganga) | 4.20 | 🟡 Alert | 0.368 | 🔺 Rising |
| 2026-12-02 18:02:01 | Nawalapitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 1.271 | 🔺 Rising |
| 2026-12-02 18:08:13 | Horowpothana (Yan Oya) | 4.40 | 🟢 Normal | 0.605 | 🔺 Rising |
| 2026-12-02 18:05:27 | Glencourse (Kelani Ganga) | 10.58 | 🟢 Normal | 0.541 | 🔺 Rising |
| 2026-12-02 18:04:20 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | 0.401 | 🔺 Rising |
| 2026-12-02 18:06:33 | Pitabeddara (Nilwala Ganga) | 2.30 | 🟢 Normal | 0.336 | 🔺 Rising |
| 2026-12-02 18:03:05 | Kithulgala (Kelani Ganga) | 2.07 | 🟢 Normal | 0.219 | 🔺 Rising |
| 2026-12-02 18:02:40 | Rathnapura (Kalu Ganga) | 2.18 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-02 18:06:29 | Baddegama (Gin Ganga) | 2.04 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-02 18:05:52 | Deraniyagala (Kelani Ganga) | 0.87 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-02 18:04:34 | Padiyathalawa (Maduru Oya) | 1.02 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-02 18:02:41 | Yaka Wewa (Ma Oya) | 0.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 18:02:08 | Thawalama (Gin Ganga) | 2.69 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 18:02:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.14 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-02 18:06:47 | Holombuwa (Kelani Ganga) | 1.24 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-02 18:04:27 | Hanwella (Kelani Ganga) | 1.74 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 18:03:15 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-02 18:01:17 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 18:00:14 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 18:06:05 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 17:08:12 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-02 18:07:51 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 18:01:47 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 18:01:36 | Peradeniya (Mahaweli Ganga) | 2.84 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 18:00:17 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 18:04:58 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 18:09:23 | Urawa (Nilwala Ganga) | 2.28 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 18:06:05 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 18:03:23 | Nakkala (Kumbukkan Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:21 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:04:02 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:05:38 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:02:14 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:58 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:03:36 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | -0.010 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 18:04:35 | Norwood (Kelani Ganga) | 1.14 | 🟢 Normal | -0.098 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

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

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)