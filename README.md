# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_17:03:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,922 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 17:03:32 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:03:04 | Weraganthota (Mahaweli Ganga) | -2.48 | 🟢 Normal | -0.052 |  |
| 2026-11-30 17:02:57 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.62 | 🟢 Normal | -0.043 |  |
| 2026-11-30 17:02:49 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:02:47 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 17:02:46 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 17:02:45 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:36 | Giriulla (Maha Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:34 | Thanthirimale (Malwathu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:33 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:02:32 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-11-30 17:02:16 | Dunamale (Aththanagalu Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:01:46 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | -0.011 |  |
| 2026-11-30 17:01:30 | Panadugama (Nilwala Ganga) | 5.48 | 🟡 Alert | -0.054 |  |
| 2026-11-30 17:01:24 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:00:59 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-30 17:00:55 | Pitabeddara (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-11-30 17:00:40 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:00:32 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:28:21 | Panadugama (Nilwala Ganga) | 5.51 | 🟡 Alert | -0.054 |  |
| 2026-11-30 16:26:41 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 17:02:46 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 17:01:30 | Panadugama (Nilwala Ganga) | 5.48 | 🟡 Alert | -0.054 |  |
| 2026-11-30 17:02:32 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | 0.317 | 🔺 Rising |
| 2026-11-30 16:05:19 | Manampitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 16:02:44 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-11-30 17:00:59 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-30 17:02:47 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 16:03:39 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 16:08:14 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-30 17:00:32 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:02:24 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:02:49 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:00:40 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:09:52 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:01:11 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 15:59:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:01:24 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 17:02:33 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:03:51 | Badalgama (Maha Oya) | 2.82 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:09:16 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:10:00 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.009 |  |
| 2026-11-30 16:02:49 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:16 | Dunamale (Aththanagalu Oya) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:34 | Thanthirimale (Malwathu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:45 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:03:32 | Hanwella (Kelani Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:36 | Giriulla (Maha Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:02:57 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-11-30 17:01:46 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | -0.011 |  |
| 2026-11-30 16:02:28 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.012 |  |
| 2026-11-30 17:00:55 | Pitabeddara (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.020 |  |
| 2026-11-30 16:02:24 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.031 |  |
| 2026-11-30 16:17:01 | Baddegama (Gin Ganga) | 2.00 | 🟢 Normal | -0.034 |  |
| 2026-11-30 17:02:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.62 | 🟢 Normal | -0.043 |  |
| 2026-11-30 16:04:12 | Rathnapura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.045 |  |
| 2026-11-30 17:03:04 | Weraganthota (Mahaweli Ganga) | -2.48 | 🟢 Normal | -0.052 |  |
| 2026-11-30 16:19:23 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.052 |  |
| 2026-11-30 16:04:17 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.058 |  |
| 2026-11-30 16:04:29 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | -0.081 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)