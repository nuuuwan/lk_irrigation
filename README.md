# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_22:03:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,851 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 22:03:47 | Deraniyagala (Kelani Ganga) | 1.04 | 🟢 Normal | -0.122 |  |
| 2026-12-12 22:03:40 | Hanwella (Kelani Ganga) | 2.10 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-12 22:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-12-12 22:03:27 | Nawalapitiya (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.040 |  |
| 2026-12-12 22:03:18 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 22:03:06 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 22:03:02 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-12 22:02:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:02:49 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 22:02:45 | Siyambalanduwa (Heda Oya) | 1.86 | 🟢 Normal | -0.041 |  |
| 2026-12-12 22:02:35 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.100 |  |
| 2026-12-12 22:02:33 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:02:18 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.098 |  |
| 2026-12-12 22:02:15 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | -0.066 |  |
| 2026-12-12 22:02:00 | Nakkala (Kumbukkan Oya) | 2.13 | 🟢 Normal | -0.021 |  |
| 2026-12-12 22:01:53 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:01:45 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:01:36 | Moragaswewa (Deduru Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-12 22:01:28 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.034 |  |
| 2026-12-12 22:01:21 | Thanamalwila (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:00:53 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.267 | 🔺 Rising |
| 2026-12-12 22:00:52 | Thaldena (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.285 |  |
| 2026-12-12 22:00:44 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-12 22:00:32 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-12 21:29:06 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.024 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-12 21:04:58 | Magura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.270 | 🔺 Rising |
| 2026-12-12 22:00:53 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.267 | 🔺 Rising |
| 2026-12-12 22:03:40 | Hanwella (Kelani Ganga) | 2.10 | 🟢 Normal | 0.241 | 🔺 Rising |
| 2026-12-12 21:08:45 | Rathnapura (Kalu Ganga) | 2.85 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-12 22:03:02 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-12 22:03:18 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-12 21:03:26 | Peradeniya (Mahaweli Ganga) | 3.44 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 21:08:24 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 22:03:06 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 22:02:49 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:01:53 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 19:08:54 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:00:32 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-12 21:07:02 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:02:55 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:02:33 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 21:06:46 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-12 21:09:00 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:01:45 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:01:21 | Thanamalwila (Kirindi Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-12 22:01:36 | Moragaswewa (Deduru Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-12 21:07:09 | Badalgama (Maha Oya) | 2.92 | 🟢 Normal | -0.010 |  |
| 2026-12-12 22:00:44 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-12 21:06:04 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-12 22:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-12-12 22:02:00 | Nakkala (Kumbukkan Oya) | 2.13 | 🟢 Normal | -0.021 |  |
| 2026-12-12 21:29:06 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.024 |  |
| 2026-12-12 22:01:28 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.034 |  |
| 2026-12-12 22:03:27 | Nawalapitiya (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.040 |  |
| 2026-12-12 22:02:45 | Siyambalanduwa (Heda Oya) | 1.86 | 🟢 Normal | -0.041 |  |
| 2026-12-12 21:03:02 | Manampitiya (Mahaweli Ganga) | 2.88 | 🟢 Normal | -0.052 |  |
| 2026-12-12 22:02:15 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | -0.066 |  |
| 2026-12-12 22:02:18 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | -0.098 |  |
| 2026-12-12 22:02:35 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.100 |  |
| 2026-12-12 22:03:47 | Deraniyagala (Kelani Ganga) | 1.04 | 🟢 Normal | -0.122 |  |
| 2026-12-12 22:00:52 | Thaldena (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.285 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)