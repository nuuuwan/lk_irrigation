# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_19:28:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,588 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 19:28:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | -0.007 |  |
| 2026-12-04 19:10:30 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | 0.085 | 🔺 Rising |
| 2026-12-04 19:08:13 | Magura (Kalu Ganga) | 4.64 | 🟡 Alert | -0.045 |  |
| 2026-12-04 19:07:24 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-04 19:07:21 | Giriulla (Maha Oya) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-04 19:07:19 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | -0.069 |  |
| 2026-12-04 19:06:43 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-04 19:06:16 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-04 19:06:01 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-04 19:05:52 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | -0.023 |  |
| 2026-12-04 19:05:44 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | -0.031 |  |
| 2026-12-04 19:05:38 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-04 19:05:26 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 19:05:14 | Manampitiya (Mahaweli Ganga) | 1.93 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-04 19:05:11 | Hanwella (Kelani Ganga) | 2.16 | 🟢 Normal | -0.059 |  |
| 2026-12-04 19:04:41 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-04 19:04:34 | Moragaswewa (Deduru Oya) | 2.33 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 19:04:01 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 19:03:51 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-04 19:03:49 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:03:47 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:03:18 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:03:15 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.019 |  |
| 2026-12-04 19:03:13 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | -0.049 |  |
| 2026-12-04 19:03:02 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:01:58 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:52 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.049 |  |
| 2026-12-04 19:01:35 | Baddegama (Gin Ganga) | 2.93 | 🟢 Normal | -0.037 |  |
| 2026-12-04 19:01:33 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:21 | Horowpothana (Yan Oya) | 3.70 | 🟢 Normal | -0.030 |  |
| 2026-12-04 19:01:19 | Peradeniya (Mahaweli Ganga) | 2.47 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-04 19:01:18 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:18 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | -0.022 |  |
| 2026-12-04 19:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:01:05 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 19:00:56 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 19:10:30 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | 0.085 | 🔺 Rising |
| 2026-12-04 19:28:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | -0.007 |  |
| 2026-12-04 19:01:18 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | -0.022 |  |
| 2026-12-04 19:08:13 | Magura (Kalu Ganga) | 4.64 | 🟡 Alert | -0.045 |  |
| 2026-12-04 19:07:24 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-04 19:06:16 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-04 19:03:51 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-04 19:06:01 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-04 19:01:19 | Peradeniya (Mahaweli Ganga) | 2.47 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-04 19:05:38 | Glencourse (Kelani Ganga) | 9.97 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-04 19:05:14 | Manampitiya (Mahaweli Ganga) | 1.93 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-04 19:01:05 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 19:04:01 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 19:06:43 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-04 19:04:34 | Moragaswewa (Deduru Oya) | 2.33 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-04 19:05:26 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 19:00:56 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:33 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:03:47 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:18 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:58 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:03:18 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:04:41 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-04 19:03:49 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:03:02 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:07:21 | Giriulla (Maha Oya) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-04 19:03:15 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | -0.019 |  |
| 2026-12-04 19:05:52 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | -0.023 |  |
| 2026-12-04 19:01:21 | Horowpothana (Yan Oya) | 3.70 | 🟢 Normal | -0.030 |  |
| 2026-12-04 19:05:44 | Badalgama (Maha Oya) | 2.94 | 🟢 Normal | -0.031 |  |
| 2026-12-04 19:01:35 | Baddegama (Gin Ganga) | 2.93 | 🟢 Normal | -0.037 |  |
| 2026-12-04 19:01:52 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.049 |  |
| 2026-12-04 19:03:13 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | -0.049 |  |
| 2026-12-04 19:05:11 | Hanwella (Kelani Ganga) | 2.16 | 🟢 Normal | -0.059 |  |
| 2026-12-04 19:07:19 | Dunamale (Aththanagalu Oya) | 2.42 | 🟢 Normal | -0.069 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)