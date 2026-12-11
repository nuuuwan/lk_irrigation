# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_06:18:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,337 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 06:18:33 | Moragaswewa (Deduru Oya) | 3.65 | 🟢 Normal | -0.184 |  |
| 2026-12-11 06:16:16 | Holombuwa (Kelani Ganga) | 0.91 | 🟢 Normal | -0.017 |  |
| 2026-12-11 06:15:34 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 06:12:27 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.009 |  |
| 2026-12-11 06:08:22 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:07:52 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:07:51 | Horowpothana (Yan Oya) | 2.98 | 🟢 Normal | -0.033 |  |
| 2026-12-11 06:07:48 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | -0.009 |  |
| 2026-12-11 06:07:20 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.177 |  |
| 2026-12-11 06:06:21 | Katharagama (Menik Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:06:20 | Peradeniya (Mahaweli Ganga) | 2.90 | 🟢 Normal | -0.018 |  |
| 2026-12-11 06:04:20 | Badalgama (Maha Oya) | 3.33 | 🟢 Normal | -0.020 |  |
| 2026-12-11 06:03:47 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 06:03:45 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:03:45 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | -0.021 |  |
| 2026-12-11 06:03:37 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:03:35 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.019 |  |
| 2026-12-11 06:03:26 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:03:20 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.089 |  |
| 2026-12-11 06:03:13 | Nakkala (Kumbukkan Oya) | 1.75 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:03:02 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | -0.031 |  |
| 2026-12-11 06:02:42 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | -0.080 |  |
| 2026-12-11 06:02:30 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:02:24 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:02:22 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:02:18 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:01:59 | Manampitiya (Mahaweli Ganga) | 4.12 | 🟡 Alert | 0.000 |  |
| 2026-12-11 06:01:42 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | -0.089 |  |
| 2026-12-11 06:01:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | 0.169 | 🔺 Rising |
| 2026-12-11 06:01:16 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-11 06:01:15 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-11 06:00:39 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.012 |  |
| 2026-12-11 06:00:09 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:54:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | 0.169 | 🔺 Rising |
| 2026-12-11 05:45:42 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.008 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-11 06:01:59 | Manampitiya (Mahaweli Ganga) | 4.12 | 🟡 Alert | 0.000 |  |
| 2026-12-11 06:01:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | 0.169 | 🔺 Rising |
| 2026-12-11 06:15:34 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 06:03:47 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 04:06:00 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 06:00:09 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:08:22 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:03:37 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:02:24 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:02:18 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:03:45 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-11 06:07:52 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-11 05:45:42 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.008 |  |
| 2026-12-11 06:12:27 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.009 |  |
| 2026-12-11 06:07:48 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | -0.009 |  |
| 2026-12-11 06:03:13 | Nakkala (Kumbukkan Oya) | 1.75 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:02:22 | Ellagawa (Kalu Ganga) | 5.16 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:02:30 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:06:21 | Katharagama (Menik Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:03:26 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-11 06:01:15 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-11 06:00:39 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.012 |  |
| 2026-12-11 06:16:16 | Holombuwa (Kelani Ganga) | 0.91 | 🟢 Normal | -0.017 |  |
| 2026-12-11 06:06:20 | Peradeniya (Mahaweli Ganga) | 2.90 | 🟢 Normal | -0.018 |  |
| 2026-12-11 06:03:35 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.019 |  |
| 2026-12-11 06:04:20 | Badalgama (Maha Oya) | 3.33 | 🟢 Normal | -0.020 |  |
| 2026-12-11 06:01:16 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.020 |  |
| 2026-12-11 06:03:45 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | -0.021 |  |
| 2026-12-11 06:03:02 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | -0.031 |  |
| 2026-12-11 06:07:51 | Horowpothana (Yan Oya) | 2.98 | 🟢 Normal | -0.033 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-11 06:02:42 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | -0.080 |  |
| 2026-12-11 06:03:20 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.089 |  |
| 2026-12-11 06:01:42 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | -0.089 |  |
| 2026-12-11 06:07:20 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.177 |  |
| 2026-12-11 06:18:33 | Moragaswewa (Deduru Oya) | 3.65 | 🟢 Normal | -0.184 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)