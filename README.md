# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_00:12:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,977 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Dunamale — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 00:12:58 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.028 |  |
| 2026-12-03 00:12:08 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-03 00:12:04 | Baddegama (Gin Ganga) | 2.52 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-03 00:08:38 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 00:07:31 | Pitabeddara (Nilwala Ganga) | 2.95 | 🟢 Normal | -54.000 |  |
| 2026-12-03 00:07:29 | Pitabeddara (Nilwala Ganga) | 2.98 | 🟢 Normal | -54.000 |  |
| 2026-12-03 00:07:21 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-03 00:07:02 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-03 00:06:06 | Thawalama (Gin Ganga) | 2.70 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-03 00:05:51 | Hanwella (Kelani Ganga) | 3.26 | 🟢 Normal | 0.226 | 🔺 Rising |
| 2026-12-03 00:04:38 | Yaka Wewa (Ma Oya) | 2.95 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-03 00:04:38 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:03:31 | Glencourse (Kelani Ganga) | 12.07 | 🟢 Normal | -0.029 |  |
| 2026-12-03 00:03:18 | Thaldena (Mahaweli Ganga) | 0.56 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-03 00:03:16 | Giriulla (Maha Oya) | 2.24 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 00:03:14 | Dunamale (Aththanagalu Oya) | 3.35 | 🟡 Alert | 0.148 | 🔺 Rising |
| 2026-12-03 00:03:04 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 00:02:49 | Holombuwa (Kelani Ganga) | 1.32 | 🟢 Normal | -0.279 |  |
| 2026-12-03 00:02:45 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-03 00:02:29 | Panadugama (Nilwala Ganga) | 5.38 | 🟡 Alert | 6.000 | 🔺 Rising |
| 2026-12-03 00:02:27 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 00:02:24 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:02:24 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.030 |  |
| 2026-12-03 00:02:11 | Panadugama (Nilwala Ganga) | 5.35 | 🟡 Alert | 6.000 | 🔺 Rising |
| 2026-12-03 00:02:11 | Peradeniya (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-03 00:01:59 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.149 |  |
| 2026-12-03 00:00:59 | Thalgahagoda (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 00:00:43 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 00:00:37 | Wellawaya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-03 00:00:29 | Moraketiya (Walawe Ganga) | 2.38 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 00:00:17 | Horowpothana (Yan Oya) | 4.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 00:00:13 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 00:02:29 | Panadugama (Nilwala Ganga) | 5.38 | 🟡 Alert | 6.000 | 🔺 Rising |
| 2026-12-03 00:03:14 | Dunamale (Aththanagalu Oya) | 3.35 | 🟡 Alert | 0.148 | 🔺 Rising |
| 2026-12-02 22:04:20 | Magura (Kalu Ganga) | 4.60 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-03 00:05:51 | Hanwella (Kelani Ganga) | 3.26 | 🟢 Normal | 0.226 | 🔺 Rising |
| 2026-12-03 00:02:11 | Peradeniya (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-03 00:07:02 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-03 00:04:38 | Yaka Wewa (Ma Oya) | 2.95 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-03 00:12:08 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-03 00:03:16 | Giriulla (Maha Oya) | 2.24 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 23:01:21 | Rathnapura (Kalu Ganga) | 2.81 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-03 00:12:04 | Baddegama (Gin Ganga) | 2.52 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-12-03 00:00:37 | Wellawaya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-03 00:07:21 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 00:03:04 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-03 00:00:29 | Moraketiya (Walawe Ganga) | 2.38 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 00:06:06 | Thawalama (Gin Ganga) | 2.70 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-03 00:03:18 | Thaldena (Mahaweli Ganga) | 0.56 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-03 00:00:43 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 00:02:27 | Ellagawa (Kalu Ganga) | 5.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 00:00:17 | Horowpothana (Yan Oya) | 4.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 00:00:59 | Thalgahagoda (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 23:03:21 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:02:24 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:01:59 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:04:38 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-03 00:08:38 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 00:00:13 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-03 00:02:45 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-03 00:12:58 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | -0.028 |  |
| 2026-12-03 00:03:31 | Glencourse (Kelani Ganga) | 12.07 | 🟢 Normal | -0.029 |  |
| 2026-12-03 00:02:24 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.030 |  |
| 2026-12-02 22:07:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.98 | 🟢 Normal | -0.032 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 23:05:19 | Urawa (Nilwala Ganga) | 1.76 | 🟢 Normal | -0.141 |  |
| 2026-12-03 00:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.149 |  |
| 2026-12-03 00:02:49 | Holombuwa (Kelani Ganga) | 1.32 | 🟢 Normal | -0.279 |  |
| 2026-12-03 00:07:31 | Pitabeddara (Nilwala Ganga) | 2.95 | 🟢 Normal | -54.000 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)