# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_11:06:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,522 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 11:06:39 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:06:18 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:06:12 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:06:00 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:05:59 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | -0.105 |  |
| 2026-12-11 11:05:15 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:04:45 | Baddegama (Gin Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-11 11:04:28 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.032 |  |
| 2026-12-11 11:03:58 | Galgamuwa (Mee Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-12-11 11:03:57 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:03:28 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 11:03:07 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:02:59 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:02:49 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | -0.011 |  |
| 2026-12-11 11:02:46 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:02:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-11 11:02:33 | Katharagama (Menik Ganga) | 1.30 | 🟢 Normal | -0.161 |  |
| 2026-12-11 11:02:27 | Giriulla (Maha Oya) | 2.08 | 🟢 Normal | -0.020 |  |
| 2026-12-11 11:02:27 | Nakkala (Kumbukkan Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:02:22 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:02:18 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:02:09 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.043 |  |
| 2026-12-11 11:01:43 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:01:42 | Thanthirimale (Malwathu Oya) | 7.18 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 11:01:19 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-11 11:00:45 | Manampitiya (Mahaweli Ganga) | 4.05 | 🟡 Alert | -0.040 |  |
| 2026-12-11 11:00:14 | Weraganthota (Mahaweli Ganga) | -0.59 | 🟢 Normal | -1.258 |  |
| 2026-12-11 10:23:51 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 11:01:42 | Thanthirimale (Malwathu Oya) | 7.18 | 🟠 Minor Flood | -0.020 |  |
| 2026-12-11 11:00:45 | Manampitiya (Mahaweli Ganga) | 4.05 | 🟡 Alert | -0.040 |  |
| 2026-12-11 11:02:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.30 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-11 11:01:19 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-11 11:03:28 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-11 11:06:12 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:02:22 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:23:51 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:01:43 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:02:46 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:02:59 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:06:39 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:06:18 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:59 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:03:57 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 11:03:57 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 10:07:29 | Peradeniya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.009 |  |
| 2026-12-11 11:03:07 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:06:00 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:02:27 | Nakkala (Kumbukkan Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:05:15 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:02:18 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-11 11:02:49 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | -0.011 |  |
| 2026-12-11 09:20:33 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.017 |  |
| 2026-12-11 10:07:35 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.019 |  |
| 2026-12-11 11:03:58 | Galgamuwa (Mee Oya) | 1.95 | 🟢 Normal | -0.020 |  |
| 2026-12-11 11:04:45 | Baddegama (Gin Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:05:53 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | -0.020 |  |
| 2026-12-11 11:02:27 | Giriulla (Maha Oya) | 2.08 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:04:40 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-11 10:02:06 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | -0.021 |  |
| 2026-12-11 10:15:05 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.027 |  |
| 2026-12-11 11:04:28 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.032 |  |
| 2026-12-11 11:02:09 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.043 |  |
| 2026-12-11 10:13:01 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.058 |  |
| 2026-12-11 11:05:59 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | -0.105 |  |
| 2026-12-11 10:09:01 | Moragaswewa (Deduru Oya) | 3.31 | 🟢 Normal | -0.137 |  |
| 2026-12-11 11:02:33 | Katharagama (Menik Ganga) | 1.30 | 🟢 Normal | -0.161 |  |
| 2026-12-11 11:00:14 | Weraganthota (Mahaweli Ganga) | -0.59 | 🟢 Normal | -1.258 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)