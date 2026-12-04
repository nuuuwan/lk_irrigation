# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_10:21:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,240 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 10:21:45 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.054 |  |
| 2026-12-04 10:15:17 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.042 |  |
| 2026-12-04 10:15:01 | Magura (Kalu Ganga) | 5.29 | 🟡 Alert | -0.075 |  |
| 2026-12-04 10:14:12 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-04 10:09:39 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-04 10:09:07 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-04 10:08:16 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:07:15 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:06:54 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | -0.018 |  |
| 2026-12-04 10:06:53 | Badalgama (Maha Oya) | 3.18 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:06:52 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.019 |  |
| 2026-12-04 10:06:30 | Baddegama (Gin Ganga) | 3.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 10:06:15 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:06:04 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:05:25 | Thaldena (Mahaweli Ganga) | 0.63 | 🟢 Normal | -0.019 |  |
| 2026-12-04 10:05:21 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:05:13 | Putupaula (Kalu Ganga) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 10:04:56 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.047 |  |
| 2026-12-04 10:04:53 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.021 |  |
| 2026-12-04 10:04:49 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.020 |  |
| 2026-12-04 10:04:40 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:03:18 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-04 10:03:06 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:02:56 | Hanwella (Kelani Ganga) | 2.64 | 🟢 Normal | -0.061 |  |
| 2026-12-04 10:02:55 | Dunamale (Aththanagalu Oya) | 2.86 | 🟢 Normal | -0.040 |  |
| 2026-12-04 10:02:42 | Moragaswewa (Deduru Oya) | 1.77 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-04 10:02:41 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-04 10:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.26 | 🟡 Alert | -0.010 |  |
| 2026-12-04 10:02:06 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.020 |  |
| 2026-12-04 10:01:35 | Giriulla (Maha Oya) | 1.91 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:01:33 | Weraganthota (Mahaweli Ganga) | -1.74 | 🟢 Normal | -0.032 |  |
| 2026-12-04 10:01:28 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | -0.096 |  |
| 2026-12-04 10:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:01:22 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:01:18 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:00:39 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | -0.033 |  |
| 2026-12-04 10:00:19 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:00:06 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 10:09:39 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-04 10:02:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.26 | 🟡 Alert | -0.010 |  |
| 2026-12-04 10:04:53 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.021 |  |
| 2026-12-04 10:15:01 | Magura (Kalu Ganga) | 5.29 | 🟡 Alert | -0.075 |  |
| 2026-12-04 10:09:07 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-04 10:02:42 | Moragaswewa (Deduru Oya) | 1.77 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-04 10:06:30 | Baddegama (Gin Ganga) | 3.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 10:05:13 | Putupaula (Kalu Ganga) | 1.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 10:06:15 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:00:19 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:01:22 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 09:04:17 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:03:06 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:06:04 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:04:40 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:08:16 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:01:18 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:07:15 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 10:14:12 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-04 10:02:41 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-04 10:03:18 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | -0.010 |  |
| 2026-12-04 10:06:54 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | -0.018 |  |
| 2026-12-04 10:05:25 | Thaldena (Mahaweli Ganga) | 0.63 | 🟢 Normal | -0.019 |  |
| 2026-12-04 10:06:52 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.019 |  |
| 2026-12-04 10:04:49 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.020 |  |
| 2026-12-04 10:02:06 | Peradeniya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.020 |  |
| 2026-12-04 10:06:53 | Badalgama (Maha Oya) | 3.18 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:05:21 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:01:35 | Giriulla (Maha Oya) | 1.91 | 🟢 Normal | -0.030 |  |
| 2026-12-04 10:00:06 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | -0.031 |  |
| 2026-12-04 10:01:33 | Weraganthota (Mahaweli Ganga) | -1.74 | 🟢 Normal | -0.032 |  |
| 2026-12-04 10:00:39 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | -0.033 |  |
| 2026-12-04 10:02:55 | Dunamale (Aththanagalu Oya) | 2.86 | 🟢 Normal | -0.040 |  |
| 2026-12-04 10:15:17 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.042 |  |
| 2026-12-04 10:04:56 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | -0.047 |  |
| 2026-12-04 10:21:45 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.054 |  |
| 2026-12-04 10:02:56 | Hanwella (Kelani Ganga) | 2.64 | 🟢 Normal | -0.061 |  |
| 2026-12-04 10:01:28 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | -0.096 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)