# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_08:18:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,418 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 08:18:53 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.017 |  |
| 2026-12-11 08:14:03 | Horowpothana (Yan Oya) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:11:12 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.028 |  |
| 2026-12-11 08:09:08 | Thalgahagoda (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.040 |  |
| 2026-12-11 08:08:08 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | -0.037 |  |
| 2026-12-11 08:07:40 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-11 08:06:57 | Galgamuwa (Mee Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:06:24 | Katharagama (Menik Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:06:18 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-11 08:06:05 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:06:03 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.021 |  |
| 2026-12-11 08:05:20 | Dunamale (Aththanagalu Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:05:04 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-11 08:04:42 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:04:25 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.110 |  |
| 2026-12-11 08:04:08 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-11 08:03:38 | Panadugama (Nilwala Ganga) | 3.67 | 🟢 Normal | -0.014 |  |
| 2026-12-11 08:03:34 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:03:31 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-11 08:03:23 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-11 08:03:13 | Hanwella (Kelani Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-11 08:03:03 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:03:00 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.090 |  |
| 2026-12-11 08:02:49 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:02:42 | Padiyathalawa (Maduru Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:02:36 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.060 |  |
| 2026-12-11 08:02:35 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.022 |  |
| 2026-12-11 08:02:25 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 08:02:17 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-11 08:02:14 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-11 08:01:58 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:01:54 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-11 08:01:48 | Holombuwa (Kelani Ganga) | 0.94 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-11 08:01:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:01:40 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:01:09 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:00:58 | Moragaswewa (Deduru Oya) | 3.50 | 🟢 Normal | -0.076 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 08:02:14 | Thanthirimale (Malwathu Oya) | 7.20 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-11 08:01:54 | Manampitiya (Mahaweli Ganga) | 4.11 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-11 08:06:18 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-11 08:01:48 | Holombuwa (Kelani Ganga) | 0.94 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-11 08:02:17 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-11 08:03:31 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-11 08:02:25 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 08:01:58 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:04:42 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:01:47 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:14:03 | Horowpothana (Yan Oya) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:06:57 | Galgamuwa (Mee Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:01:09 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:01:40 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:02:49 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:03:03 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:06:05 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-11 08:07:40 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-11 08:06:24 | Katharagama (Menik Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:05:20 | Dunamale (Aththanagalu Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:02:36 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:03:34 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:02:42 | Padiyathalawa (Maduru Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-11 08:05:04 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-11 08:03:38 | Panadugama (Nilwala Ganga) | 3.67 | 🟢 Normal | -0.014 |  |
| 2026-12-11 08:18:53 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.017 |  |
| 2026-12-11 08:04:08 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-11 08:03:13 | Hanwella (Kelani Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-11 08:03:23 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-11 08:06:03 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.021 |  |
| 2026-12-11 08:02:35 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.022 |  |
| 2026-12-11 08:11:12 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.028 |  |
| 2026-12-11 08:08:08 | Ellagawa (Kalu Ganga) | 5.11 | 🟢 Normal | -0.037 |  |
| 2026-12-11 08:09:08 | Thalgahagoda (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.040 |  |
| 2026-12-11 08:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | -0.060 |  |
| 2026-12-11 08:00:58 | Moragaswewa (Deduru Oya) | 3.50 | 🟢 Normal | -0.076 |  |
| 2026-12-11 08:03:00 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.090 |  |
| 2026-12-11 08:04:25 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.110 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)