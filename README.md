# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_12:11:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,691 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Moragaswewa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 12:11:56 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:10:50 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:07:54 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-10 12:07:04 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-10 12:05:59 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:05:49 | Ellagawa (Kalu Ganga) | 5.61 | 🟢 Normal | -0.039 |  |
| 2026-12-10 12:04:56 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:04:26 | Siyambalanduwa (Heda Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-10 12:04:25 | Glencourse (Kelani Ganga) | 10.37 | 🟢 Normal | -0.050 |  |
| 2026-12-10 12:04:25 | Holombuwa (Kelani Ganga) | 1.10 | 🟢 Normal | -0.029 |  |
| 2026-12-10 12:04:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | -0.011 |  |
| 2026-12-10 12:03:55 | Badalgama (Maha Oya) | 3.94 | 🟢 Normal | -0.020 |  |
| 2026-12-10 12:03:50 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:03:50 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.034 |  |
| 2026-12-10 12:03:27 | Katharagama (Menik Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:03:16 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:03:11 | Padiyathalawa (Maduru Oya) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:03:09 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | -0.021 |  |
| 2026-12-10 12:03:08 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:03:07 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.029 |  |
| 2026-12-10 12:02:59 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:54 | Panadugama (Nilwala Ganga) | 3.98 | 🟢 Normal | -0.022 |  |
| 2026-12-10 12:02:34 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.020 |  |
| 2026-12-10 12:02:28 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:26 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:02:16 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:07 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:06 | Nakkala (Kumbukkan Oya) | 2.08 | 🟢 Normal | -0.049 |  |
| 2026-12-10 12:02:03 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:01:59 | Moragaswewa (Deduru Oya) | 4.82 | 🟡 Alert | -0.278 |  |
| 2026-12-10 12:01:57 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:01:56 | Weraganthota (Mahaweli Ganga) | 1.43 | 🟢 Normal | -0.454 |  |
| 2026-12-10 12:01:50 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.022 |  |
| 2026-12-10 12:01:50 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | -0.041 |  |
| 2026-12-10 12:01:47 | Horowpothana (Yan Oya) | 5.63 | 🟢 Normal | -0.284 |  |
| 2026-12-10 12:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:01:21 | Galgamuwa (Mee Oya) | 2.68 | 🟢 Normal | -0.079 |  |
| 2026-12-10 12:01:04 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:00:13 | Thanthirimale (Malwathu Oya) | 6.17 | 🟡 Alert | 0.071 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 12:00:13 | Thanthirimale (Malwathu Oya) | 6.17 | 🟡 Alert | 0.071 | 🔺 Rising |
| 2026-12-10 12:01:59 | Moragaswewa (Deduru Oya) | 4.82 | 🟡 Alert | -0.278 |  |
| 2026-12-10 12:07:04 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-10 12:07:54 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-10 12:02:07 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:28 | Pitabeddara (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:03:50 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:16 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:03:27 | Katharagama (Menik Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:05:59 | Thawalama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:10:50 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:59 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-10 12:02:26 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:01:57 | Kithulgala (Kelani Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:11:56 | Thalgahagoda (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:03:16 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:03:08 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-10 12:04:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | -0.011 |  |
| 2026-12-10 12:04:26 | Siyambalanduwa (Heda Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-10 12:02:34 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | -0.020 |  |
| 2026-12-10 12:03:55 | Badalgama (Maha Oya) | 3.94 | 🟢 Normal | -0.020 |  |
| 2026-12-10 12:03:09 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | -0.021 |  |
| 2026-12-10 12:02:54 | Panadugama (Nilwala Ganga) | 3.98 | 🟢 Normal | -0.022 |  |
| 2026-12-10 12:01:50 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | -0.022 |  |
| 2026-12-10 12:03:07 | Thaldena (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.029 |  |
| 2026-12-10 12:04:25 | Holombuwa (Kelani Ganga) | 1.10 | 🟢 Normal | -0.029 |  |
| 2026-12-10 12:03:11 | Padiyathalawa (Maduru Oya) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:02:03 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:04:56 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.030 |  |
| 2026-12-10 12:03:50 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.034 |  |
| 2026-12-10 12:05:49 | Ellagawa (Kalu Ganga) | 5.61 | 🟢 Normal | -0.039 |  |
| 2026-12-10 12:01:50 | Putupaula (Kalu Ganga) | 0.56 | 🟢 Normal | -0.041 |  |
| 2026-12-10 12:02:06 | Nakkala (Kumbukkan Oya) | 2.08 | 🟢 Normal | -0.049 |  |
| 2026-12-10 12:04:25 | Glencourse (Kelani Ganga) | 10.37 | 🟢 Normal | -0.050 |  |
| 2026-12-10 12:01:21 | Galgamuwa (Mee Oya) | 2.68 | 🟢 Normal | -0.079 |  |
| 2026-12-10 12:01:47 | Horowpothana (Yan Oya) | 5.63 | 🟢 Normal | -0.284 |  |
| 2026-12-10 12:01:56 | Weraganthota (Mahaweli Ganga) | 1.43 | 🟢 Normal | -0.454 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)