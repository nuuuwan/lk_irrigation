# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_18:03:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,078 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Urawa — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 18:03:31 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 18:03:27 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | -0.020 |  |
| 2026-11-29 18:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.63 | 🟢 Normal | -0.030 |  |
| 2026-11-29 18:03:24 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | -0.079 |  |
| 2026-11-29 18:03:21 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 18:03:03 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.032 |  |
| 2026-11-29 18:03:01 | Dunamale (Aththanagalu Oya) | 2.79 | 🟢 Normal | -0.012 |  |
| 2026-11-29 18:02:49 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 18:02:41 | Thaldena (Mahaweli Ganga) | 0.53 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:02:40 | Rathnapura (Kalu Ganga) | 2.54 | 🟢 Normal | -0.062 |  |
| 2026-11-29 18:02:39 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | -0.011 |  |
| 2026-11-29 18:02:37 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.040 |  |
| 2026-11-29 18:02:34 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:02:31 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:02:30 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:02:13 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:02:08 | Hanwella (Kelani Ganga) | 2.38 | 🟢 Normal | -0.071 |  |
| 2026-11-29 18:01:50 | Thawalama (Gin Ganga) | 2.14 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-11-29 18:01:39 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:01:28 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.080 |  |
| 2026-11-29 18:01:18 | Kuda Oya (Kirindi Oya) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:01:11 | Pitabeddara (Nilwala Ganga) | 3.47 | 🟢 Normal | 0.418 | 🔺 Rising |
| 2026-11-29 18:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:01:04 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | -0.012 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-29 18:00:41 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:00:30 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:21:25 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 17:03:58 | Urawa (Nilwala Ganga) | 2.98 | 🟡 Alert | 0.596 | 🔺 Rising |
| 2026-11-29 17:06:38 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-11-29 18:01:11 | Pitabeddara (Nilwala Ganga) | 3.47 | 🟢 Normal | 0.418 | 🔺 Rising |
| 2026-11-29 18:01:50 | Thawalama (Gin Ganga) | 2.14 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-11-29 17:19:06 | Magura (Kalu Ganga) | 2.59 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-11-29 18:03:31 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 18:02:49 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 17:05:58 | Norwood (Kelani Ganga) | 0.88 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-29 18:00:41 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:13:33 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:00:30 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 17:02:16 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:02:13 | Moraketiya (Walawe Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:02:31 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:03:21 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-11-29 18:02:34 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:01:18 | Kuda Oya (Kirindi Oya) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:01:39 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:02:41 | Thaldena (Mahaweli Ganga) | 0.53 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:02:30 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 18:02:39 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | -0.011 |  |
| 2026-11-29 18:01:04 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | -0.012 |  |
| 2026-11-29 18:03:01 | Dunamale (Aththanagalu Oya) | 2.79 | 🟢 Normal | -0.012 |  |
| 2026-11-29 18:03:27 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | -0.020 |  |
| 2026-11-29 17:06:52 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 18:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.63 | 🟢 Normal | -0.030 |  |
| 2026-11-29 18:03:03 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.032 |  |
| 2026-11-29 18:02:37 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.040 |  |
| 2026-11-29 17:08:13 | Baddegama (Gin Ganga) | 2.53 | 🟢 Normal | -0.058 |  |
| 2026-11-29 17:05:02 | Glencourse (Kelani Ganga) | 10.20 | 🟢 Normal | -0.062 |  |
| 2026-11-29 18:02:40 | Rathnapura (Kalu Ganga) | 2.54 | 🟢 Normal | -0.062 |  |
| 2026-11-29 18:02:08 | Hanwella (Kelani Ganga) | 2.38 | 🟢 Normal | -0.071 |  |
| 2026-11-29 17:02:01 | Ellagawa (Kalu Ganga) | 6.74 | 🟢 Normal | -0.072 |  |
| 2026-11-29 18:03:24 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | -0.079 |  |
| 2026-11-29 18:01:28 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.080 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |

## River Water Level Charts by Station

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)