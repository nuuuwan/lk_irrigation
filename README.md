# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--11_12:13:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,572 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 12:13:02 | Magura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:10:39 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 1.184 | 🔺 Rising |
| 2026-12-11 12:08:49 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.028 |  |
| 2026-12-11 12:08:15 | Panadugama (Nilwala Ganga) | 3.62 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:06:07 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:05:50 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.188 |  |
| 2026-12-11 12:05:44 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:05:29 | Thalgahagoda (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.089 |  |
| 2026-12-11 12:05:05 | Galgamuwa (Mee Oya) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-11 12:05:01 | Thanthirimale (Malwathu Oya) | 7.16 | 🟠 Minor Flood | -0.019 |  |
| 2026-12-11 12:04:58 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:04:38 | Badalgama (Maha Oya) | 3.23 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:04:36 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | -0.020 |  |
| 2026-12-11 12:04:32 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:04:32 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:04:29 | Manampitiya (Mahaweli Ganga) | 4.00 | 🟡 Alert | -0.047 |  |
| 2026-12-11 12:04:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-11 12:03:47 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:03:44 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:03:14 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:03:09 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-11 12:03:05 | Moragaswewa (Deduru Oya) | 3.15 | 🟢 Normal | -0.099 |  |
| 2026-12-11 12:02:49 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:02:36 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-11 12:02:34 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-11 12:02:33 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:02:33 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-11 12:02:23 | Baddegama (Gin Ganga) | 1.27 | 🟢 Normal | -0.021 |  |
| 2026-12-11 12:02:07 | Katharagama (Menik Ganga) | 1.23 | 🟢 Normal | -0.071 |  |
| 2026-12-11 12:02:06 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:01:59 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.011 |  |
| 2026-12-11 12:01:41 | Peradeniya (Mahaweli Ganga) | 3.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-11 12:01:39 | Giriulla (Maha Oya) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-11 12:01:35 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:01:26 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:01:15 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-11 12:00:25 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:00:09 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.031 |  |
| 2026-12-11 11:29:16 | Horowpothana (Yan Oya) | 2.85 | 🟢 Normal | -0.024 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 12:05:01 | Thanthirimale (Malwathu Oya) | 7.16 | 🟠 Minor Flood | -0.019 |  |
| 2026-12-11 12:04:29 | Manampitiya (Mahaweli Ganga) | 4.00 | 🟡 Alert | -0.047 |  |
| 2026-12-11 12:10:39 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 1.184 | 🔺 Rising |
| 2026-12-11 12:02:33 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-11 12:01:41 | Peradeniya (Mahaweli Ganga) | 3.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-11 12:03:09 | Putupaula (Kalu Ganga) | 0.47 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-11 12:04:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-11 12:01:15 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-11 12:02:49 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:13:02 | Magura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:02:33 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:04:32 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:03:14 | Hanwella (Kelani Ganga) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:03:44 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:01:26 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:00:25 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:05:44 | Dunamale (Aththanagalu Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:04:32 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:02:06 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:03:47 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:04:58 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-11 12:06:07 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:01:35 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:08:15 | Panadugama (Nilwala Ganga) | 3.62 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:04:38 | Badalgama (Maha Oya) | 3.23 | 🟢 Normal | -0.010 |  |
| 2026-12-11 12:01:59 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.011 |  |
| 2026-12-11 12:02:34 | Thaldena (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-11 12:02:36 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-11 12:04:36 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | -0.020 |  |
| 2026-12-11 12:01:39 | Giriulla (Maha Oya) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-11 12:02:23 | Baddegama (Gin Ganga) | 1.27 | 🟢 Normal | -0.021 |  |
| 2026-12-11 11:29:16 | Horowpothana (Yan Oya) | 2.85 | 🟢 Normal | -0.024 |  |
| 2026-12-11 12:08:49 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.028 |  |
| 2026-12-11 12:05:05 | Galgamuwa (Mee Oya) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-11 12:00:09 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.031 |  |
| 2026-12-11 12:02:07 | Katharagama (Menik Ganga) | 1.23 | 🟢 Normal | -0.071 |  |
| 2026-12-11 12:05:29 | Thalgahagoda (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.089 |  |
| 2026-12-11 12:03:05 | Moragaswewa (Deduru Oya) | 3.15 | 🟢 Normal | -0.099 |  |
| 2026-12-11 12:05:50 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.188 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)