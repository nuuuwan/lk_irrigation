# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_17:14:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,769 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 17:14:00 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -18.000 |  |
| 2026-12-11 17:13:58 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -18.000 |  |
| 2026-12-11 17:12:36 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:09:04 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 17:07:29 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.014 |  |
| 2026-12-11 17:07:24 | Galgamuwa (Mee Oya) | 1.73 | 🟢 Normal | -108.000 |  |
| 2026-12-11 17:07:23 | Galgamuwa (Mee Oya) | 1.76 | 🟢 Normal | -108.000 |  |
| 2026-12-11 17:07:01 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.029 |  |
| 2026-12-11 17:06:37 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-11 17:05:51 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.029 |  |
| 2026-12-11 17:05:00 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:04:57 | Dunamale (Aththanagalu Oya) | 1.50 | 🟢 Normal | -0.022 |  |
| 2026-12-11 17:04:36 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:04:32 | Badalgama (Maha Oya) | 3.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 17:04:26 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.012 |  |
| 2026-12-11 17:04:10 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:38 | Thanthirimale (Malwathu Oya) | 7.09 | 🟠 Minor Flood | -0.027 |  |
| 2026-12-11 17:03:26 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:25 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:19 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:18 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | -0.099 |  |
| 2026-12-11 17:03:18 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-11 17:03:18 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-11 17:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:02:38 | Manampitiya (Mahaweli Ganga) | 3.71 | 🟡 Alert | -0.042 |  |
| 2026-12-11 17:02:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-12-11 17:02:33 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.048 |  |
| 2026-12-11 17:02:25 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.030 |  |
| 2026-12-11 17:02:19 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-11 17:01:54 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.011 |  |
| 2026-12-11 17:01:45 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:01:44 | Giriulla (Maha Oya) | 1.99 | 🟢 Normal | -0.021 |  |
| 2026-12-11 17:01:34 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:01:10 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 17:01:05 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:01:05 | Moragaswewa (Deduru Oya) | 2.08 | 🟢 Normal | -0.060 |  |
| 2026-12-11 17:00:52 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.103 |  |
| 2026-12-11 17:00:49 | Horowpothana (Yan Oya) | 2.54 | 🟢 Normal | -0.115 |  |
| 2026-12-11 17:00:35 | Weraganthota (Mahaweli Ganga) | -0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:00:16 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:59:07 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:58:44 | Weraganthota (Mahaweli Ganga) | -0.19 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 17:03:38 | Thanthirimale (Malwathu Oya) | 7.09 | 🟠 Minor Flood | -0.027 |  |
| 2026-12-11 17:02:38 | Manampitiya (Mahaweli Ganga) | 3.71 | 🟡 Alert | -0.042 |  |
| 2026-12-11 17:02:19 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-11 17:01:10 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-11 17:09:04 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-11 17:06:37 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-11 17:00:35 | Weraganthota (Mahaweli Ganga) | -0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:01:05 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:01:45 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:00:16 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:26 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 16:59:07 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:02:48 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:25 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:04:36 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:04:10 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:01:34 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:12:36 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:19 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:05:00 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 17:03:18 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-11 17:02:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-12-11 17:04:32 | Badalgama (Maha Oya) | 3.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 17:01:54 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.011 |  |
| 2026-12-11 17:04:26 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.012 |  |
| 2026-12-11 17:07:29 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.014 |  |
| 2026-12-11 17:03:18 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-11 17:01:44 | Giriulla (Maha Oya) | 1.99 | 🟢 Normal | -0.021 |  |
| 2026-12-11 17:04:57 | Dunamale (Aththanagalu Oya) | 1.50 | 🟢 Normal | -0.022 |  |
| 2026-12-11 17:05:51 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.029 |  |
| 2026-12-11 17:07:01 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.029 |  |
| 2026-12-11 17:02:25 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.030 |  |
| 2026-12-11 17:02:33 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | -0.048 |  |
| 2026-12-11 17:01:05 | Moragaswewa (Deduru Oya) | 2.08 | 🟢 Normal | -0.060 |  |
| 2026-12-11 17:03:18 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | -0.099 |  |
| 2026-12-11 17:00:52 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.103 |  |
| 2026-12-11 17:00:49 | Horowpothana (Yan Oya) | 2.54 | 🟢 Normal | -0.115 |  |
| 2026-12-11 17:14:00 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | -18.000 |  |
| 2026-12-11 17:07:24 | Galgamuwa (Mee Oya) | 1.73 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)