# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_06:22:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,465 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 06:22:40 | Panadugama (Nilwala Ganga) | 4.12 | 🟢 Normal | -0.017 |  |
| 2026-12-10 06:11:18 | Holombuwa (Kelani Ganga) | 1.25 | 🟢 Normal | -0.009 |  |
| 2026-12-10 06:10:50 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.225 |  |
| 2026-12-10 06:07:59 | Thalgahagoda (Nilwala Ganga) | 1.44 | 🟡 Alert | -0.088 |  |
| 2026-12-10 06:06:44 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.028 |  |
| 2026-12-10 06:06:05 | Thanamalwila (Kirindi Oya) | 1.61 | 🟢 Normal | -0.080 |  |
| 2026-12-10 06:05:59 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.040 |  |
| 2026-12-10 06:05:41 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-10 06:05:24 | Ellagawa (Kalu Ganga) | 5.85 | 🟢 Normal | -0.019 |  |
| 2026-12-10 06:05:20 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:05:09 | Baddegama (Gin Ganga) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 06:04:42 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:04:17 | Padiyathalawa (Maduru Oya) | 1.89 | 🟢 Normal | -0.013 |  |
| 2026-12-10 06:04:06 | Badalgama (Maha Oya) | 4.10 | 🟢 Normal | -0.032 |  |
| 2026-12-10 06:03:57 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:03:28 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2026-12-10 06:03:19 | Giriulla (Maha Oya) | 3.15 | 🟢 Normal | -0.051 |  |
| 2026-12-10 06:03:19 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 06:03:19 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-10 06:03:12 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-10 06:03:04 | Siyambalanduwa (Heda Oya) | 1.78 | 🟢 Normal | -0.043 |  |
| 2026-12-10 06:03:00 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:02:54 | Magura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.011 |  |
| 2026-12-10 06:02:31 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.021 |  |
| 2026-12-10 06:02:11 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | -0.163 |  |
| 2026-12-10 06:02:10 | Hanwella (Kelani Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-10 06:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.78 | 🟢 Normal | -0.039 |  |
| 2026-12-10 06:01:51 | Kuda Oya (Kirindi Oya) | 1.81 | 🟢 Normal | -0.030 |  |
| 2026-12-10 06:01:41 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:01:33 | Thaldena (Mahaweli Ganga) | 1.51 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 06:01:32 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-10 06:01:30 | Horowpothana (Yan Oya) | 7.22 | 🟡 Alert | -0.060 |  |
| 2026-12-10 06:00:27 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-10 06:00:24 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 06:03:19 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-10 06:01:30 | Horowpothana (Yan Oya) | 7.22 | 🟡 Alert | -0.060 |  |
| 2026-12-10 06:07:59 | Thalgahagoda (Nilwala Ganga) | 1.44 | 🟡 Alert | -0.088 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-10 06:01:32 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-10 06:01:33 | Thaldena (Mahaweli Ganga) | 1.51 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 06:03:19 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-10 06:03:12 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-10 06:05:09 | Baddegama (Gin Ganga) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 06:04:42 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:01:41 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:03:00 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:03:57 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:05:20 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 06:11:18 | Holombuwa (Kelani Ganga) | 1.25 | 🟢 Normal | -0.009 |  |
| 2026-12-10 06:05:41 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-10 06:00:27 | Thawalama (Gin Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-10 06:02:54 | Magura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.011 |  |
| 2026-12-10 06:04:17 | Padiyathalawa (Maduru Oya) | 1.89 | 🟢 Normal | -0.013 |  |
| 2026-12-10 06:22:40 | Panadugama (Nilwala Ganga) | 4.12 | 🟢 Normal | -0.017 |  |
| 2026-12-10 06:05:24 | Ellagawa (Kalu Ganga) | 5.85 | 🟢 Normal | -0.019 |  |
| 2026-12-10 06:02:10 | Hanwella (Kelani Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-10 06:00:24 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | -0.020 |  |
| 2026-12-10 06:02:31 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | -0.021 |  |
| 2026-12-10 06:06:44 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.028 |  |
| 2026-12-10 06:01:51 | Kuda Oya (Kirindi Oya) | 1.81 | 🟢 Normal | -0.030 |  |
| 2026-12-10 06:03:28 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.030 |  |
| 2026-12-10 06:04:06 | Badalgama (Maha Oya) | 4.10 | 🟢 Normal | -0.032 |  |
| 2026-12-10 06:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.78 | 🟢 Normal | -0.039 |  |
| 2026-12-10 06:05:59 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.040 |  |
| 2026-12-10 06:03:04 | Siyambalanduwa (Heda Oya) | 1.78 | 🟢 Normal | -0.043 |  |
| 2026-12-10 05:01:00 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.050 |  |
| 2026-12-10 06:03:19 | Giriulla (Maha Oya) | 3.15 | 🟢 Normal | -0.051 |  |
| 2026-12-10 06:06:05 | Thanamalwila (Kirindi Oya) | 1.61 | 🟢 Normal | -0.080 |  |
| 2026-12-10 06:02:11 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | -0.163 |  |
| 2026-12-10 06:10:50 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.225 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)