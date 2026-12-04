# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_11:19:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,280 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 11:19:53 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:19:52 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:14:31 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-04 11:09:28 | Baddegama (Gin Ganga) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:08:43 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:08:40 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-04 11:08:40 | Magura (Kalu Ganga) | 5.19 | 🟡 Alert | -0.112 |  |
| 2026-12-04 11:07:15 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.048 |  |
| 2026-12-04 11:06:36 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 11:06:25 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:06:13 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.020 |  |
| 2026-12-04 11:05:57 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | -0.030 |  |
| 2026-12-04 11:05:42 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:05:30 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | -0.028 |  |
| 2026-12-04 11:05:28 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.048 |  |
| 2026-12-04 11:04:45 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:04:34 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:03:57 | Thaldena (Mahaweli Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:03:52 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:03:35 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:03:35 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.057 |  |
| 2026-12-04 11:03:21 | Dunamale (Aththanagalu Oya) | 2.84 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:03:15 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.043 |  |
| 2026-12-04 11:02:55 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.070 |  |
| 2026-12-04 11:02:47 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.029 |  |
| 2026-12-04 11:02:44 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-04 11:02:41 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-04 11:02:28 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | -0.021 |  |
| 2026-12-04 11:02:19 | Weraganthota (Mahaweli Ganga) | -1.84 | 🟢 Normal | -0.099 |  |
| 2026-12-04 11:02:19 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.24 | 🟡 Alert | -0.020 |  |
| 2026-12-04 11:02:16 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:12 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:01:54 | Yaka Wewa (Ma Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:01:21 | Moragaswewa (Deduru Oya) | 1.80 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 11:01:19 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:01:14 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:01:08 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:00:55 | Peradeniya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:00:25 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.050 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 11:06:36 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 11:06:13 | Panadugama (Nilwala Ganga) | 5.01 | 🟡 Alert | -0.020 |  |
| 2026-12-04 11:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.24 | 🟡 Alert | -0.020 |  |
| 2026-12-04 11:08:40 | Magura (Kalu Ganga) | 5.19 | 🟡 Alert | -0.112 |  |
| 2026-12-04 11:08:40 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-04 11:01:21 | Moragaswewa (Deduru Oya) | 1.80 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 11:14:31 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-04 11:03:35 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:02:12 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 11:19:53 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:19 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:09:28 | Baddegama (Gin Ganga) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:03:52 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:02:16 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:01:08 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:03:57 | Thaldena (Mahaweli Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:01:19 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:06:25 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:08:43 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:04:45 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:05:42 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:01:14 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-04 11:02:41 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.011 |  |
| 2026-12-04 11:02:44 | Siyambalanduwa (Heda Oya) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-04 11:01:54 | Yaka Wewa (Ma Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:03:21 | Dunamale (Aththanagalu Oya) | 2.84 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:04:34 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:00:55 | Peradeniya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-04 11:02:28 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | -0.021 |  |
| 2026-12-04 11:05:30 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | -0.028 |  |
| 2026-12-04 11:02:47 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.029 |  |
| 2026-12-04 11:05:57 | Badalgama (Maha Oya) | 3.15 | 🟢 Normal | -0.030 |  |
| 2026-12-04 11:03:15 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.043 |  |
| 2026-12-04 11:05:28 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.048 |  |
| 2026-12-04 11:07:15 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.048 |  |
| 2026-12-04 11:00:25 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.050 |  |
| 2026-12-04 11:03:35 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.057 |  |
| 2026-12-04 11:02:55 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.070 |  |
| 2026-12-04 11:02:19 | Weraganthota (Mahaweli Ganga) | -1.84 | 🟢 Normal | -0.099 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)