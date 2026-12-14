# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_11:27:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,244 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 11:27:51 | Thanthirimale (Malwathu Oya) | 2.56 | 🟢 Normal | -0.007 |  |
| 2026-12-14 11:15:02 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:14:09 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.063 |  |
| 2026-12-14 11:12:42 | Panadugama (Nilwala Ganga) | 3.37 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-14 11:10:50 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | -0.009 |  |
| 2026-12-14 11:10:35 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:09:53 | Moragaswewa (Deduru Oya) | 4.15 | 🟢 Normal | -0.009 |  |
| 2026-12-14 11:09:19 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:07:51 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.305 |  |
| 2026-12-14 11:07:46 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:06:59 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.009 |  |
| 2026-12-14 11:06:13 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.019 |  |
| 2026-12-14 11:06:10 | Peradeniya (Mahaweli Ganga) | 3.39 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:06:03 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.057 |  |
| 2026-12-14 11:05:47 | Baddegama (Gin Ganga) | 1.29 | 🟢 Normal | -0.032 |  |
| 2026-12-14 11:05:22 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 11:05:10 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:04:50 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:04:36 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.117 |  |
| 2026-12-14 11:04:35 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | -0.113 |  |
| 2026-12-14 11:04:32 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.029 |  |
| 2026-12-14 11:04:21 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-14 11:03:55 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | -0.079 |  |
| 2026-12-14 11:02:49 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | -0.050 |  |
| 2026-12-14 11:02:46 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.021 |  |
| 2026-12-14 11:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | -0.080 |  |
| 2026-12-14 11:02:35 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:02:33 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:02:18 | Badalgama (Maha Oya) | 3.36 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 11:02:17 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 11:02:13 | Weraganthota (Mahaweli Ganga) | 0.24 | 🟢 Normal | -0.070 |  |
| 2026-12-14 11:02:12 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:02:08 | Wellawaya (Kirindi Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:02:01 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.059 |  |
| 2026-12-14 11:01:51 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:01:47 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:01:19 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:01:16 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 11:04:35 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | -0.113 |  |
| 2026-12-14 11:02:18 | Badalgama (Maha Oya) | 3.36 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-14 11:12:42 | Panadugama (Nilwala Ganga) | 3.37 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-14 11:05:22 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 11:02:17 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 11:01:51 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:04:50 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:07:46 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:02:35 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:05:10 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:01:05 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:09:19 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:01:19 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:02:33 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:15:02 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-14 11:27:51 | Thanthirimale (Malwathu Oya) | 2.56 | 🟢 Normal | -0.007 |  |
| 2026-12-14 11:10:50 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | -0.009 |  |
| 2026-12-14 11:09:53 | Moragaswewa (Deduru Oya) | 4.15 | 🟢 Normal | -0.009 |  |
| 2026-12-14 11:06:59 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.009 |  |
| 2026-12-14 11:02:12 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:06:10 | Peradeniya (Mahaweli Ganga) | 3.39 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:01:16 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:01:47 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:02:08 | Wellawaya (Kirindi Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-14 11:04:21 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-14 11:06:13 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.019 |  |
| 2026-12-14 10:02:49 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-14 11:02:46 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.021 |  |
| 2026-12-14 11:04:32 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.029 |  |
| 2026-12-14 11:05:47 | Baddegama (Gin Ganga) | 1.29 | 🟢 Normal | -0.032 |  |
| 2026-12-14 11:02:49 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | -0.050 |  |
| 2026-12-14 11:06:03 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.057 |  |
| 2026-12-14 11:02:01 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.059 |  |
| 2026-12-14 11:14:09 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.063 |  |
| 2026-12-14 11:02:13 | Weraganthota (Mahaweli Ganga) | 0.24 | 🟢 Normal | -0.070 |  |
| 2026-12-14 11:03:55 | Hanwella (Kelani Ganga) | 2.06 | 🟢 Normal | -0.079 |  |
| 2026-12-14 11:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | -0.080 |  |
| 2026-12-14 11:04:36 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.117 |  |
| 2026-12-14 11:07:51 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.305 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)