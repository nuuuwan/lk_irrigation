# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_09:12:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,358 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 09:12:35 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:09:28 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:09:21 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-12 09:07:49 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | -0.010 |  |
| 2026-12-12 09:07:27 | Holombuwa (Kelani Ganga) | 0.83 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 09:07:11 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.055 |  |
| 2026-12-12 09:06:11 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:06:03 | Katharagama (Menik Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-12 09:05:37 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:05:19 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:05:19 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 09:05:01 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:04:25 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.025 |  |
| 2026-12-12 09:04:24 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-12 09:04:00 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | 0.000 |  |
| 2026-12-12 09:04:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.059 |  |
| 2026-12-12 09:03:56 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.019 |  |
| 2026-12-12 09:03:45 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 09:03:39 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:03:33 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 09:03:25 | Weraganthota (Mahaweli Ganga) | -0.27 | 🟢 Normal | -0.100 |  |
| 2026-12-12 09:03:18 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.023 |  |
| 2026-12-12 09:03:01 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | -0.020 |  |
| 2026-12-12 09:02:53 | Moragaswewa (Deduru Oya) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-12 09:02:42 | Hanwella (Kelani Ganga) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-12 09:02:40 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.123 |  |
| 2026-12-12 09:02:28 | Thanthirimale (Malwathu Oya) | 6.60 | 🟡 Alert | -0.050 |  |
| 2026-12-12 09:02:26 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-12 09:02:15 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | -0.049 |  |
| 2026-12-12 09:02:13 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:02:06 | Peradeniya (Mahaweli Ganga) | 3.44 | 🟢 Normal | -0.011 |  |
| 2026-12-12 09:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:02:00 | Siyambalanduwa (Heda Oya) | 1.60 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-12 09:01:58 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:38 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.101 |  |
| 2026-12-12 09:01:35 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:08 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:06 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 09:04:00 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | 0.000 |  |
| 2026-12-12 09:02:28 | Thanthirimale (Malwathu Oya) | 6.60 | 🟡 Alert | -0.050 |  |
| 2026-12-12 09:02:00 | Siyambalanduwa (Heda Oya) | 1.60 | 🟢 Normal | 0.319 | 🔺 Rising |
| 2026-12-12 09:02:26 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-12 09:05:19 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 09:03:45 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 09:07:27 | Holombuwa (Kelani Ganga) | 0.83 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 09:03:33 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 09:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:08 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:58 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:03:39 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:05:19 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:12:35 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:05:37 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:06 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:05:01 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:01:35 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:09:28 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:02:13 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:06:11 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 09:09:21 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-12 09:07:49 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | -0.010 |  |
| 2026-12-12 09:06:03 | Katharagama (Menik Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-12 09:02:06 | Peradeniya (Mahaweli Ganga) | 3.44 | 🟢 Normal | -0.011 |  |
| 2026-12-12 09:04:24 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-12 09:03:56 | Baddegama (Gin Ganga) | 1.31 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:04:14 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.019 |  |
| 2026-12-12 09:03:01 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | -0.020 |  |
| 2026-12-12 09:02:42 | Hanwella (Kelani Ganga) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-12 09:02:53 | Moragaswewa (Deduru Oya) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-12 09:03:18 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.023 |  |
| 2026-12-12 09:04:25 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.025 |  |
| 2026-12-12 09:02:15 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | -0.049 |  |
| 2026-12-12 09:07:11 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.055 |  |
| 2026-12-12 09:04:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.16 | 🟢 Normal | -0.059 |  |
| 2026-12-12 09:03:25 | Weraganthota (Mahaweli Ganga) | -0.27 | 🟢 Normal | -0.100 |  |
| 2026-12-12 09:01:38 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.101 |  |
| 2026-12-12 09:02:40 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.123 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)