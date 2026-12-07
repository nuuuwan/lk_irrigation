# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_06:19:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,788 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 06:19:25 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.230 | 🔺 Rising |
| 2026-12-07 06:14:40 | Thawalama (Gin Ganga) | 2.80 | 🟢 Normal | -0.155 |  |
| 2026-12-07 06:14:23 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 06:10:15 | Holombuwa (Kelani Ganga) | 0.99 | 🟢 Normal | -0.028 |  |
| 2026-12-07 06:09:42 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 06:08:29 | Hanwella (Kelani Ganga) | 2.50 | 🟢 Normal | -0.020 |  |
| 2026-12-07 06:08:29 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:08:21 | Peradeniya (Mahaweli Ganga) | 3.76 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-07 06:06:59 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-07 06:06:57 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-07 06:06:18 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 06:05:58 | Thalgahagoda (Nilwala Ganga) | 1.61 | 🟡 Alert | -0.021 |  |
| 2026-12-07 06:05:35 | Badalgama (Maha Oya) | 4.05 | 🟢 Normal | -0.272 |  |
| 2026-12-07 06:05:30 | Kithulgala (Kelani Ganga) | 1.96 | 🟢 Normal | 0.687 | 🔺 Rising |
| 2026-12-07 06:05:18 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.071 |  |
| 2026-12-07 06:05:08 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.022 |  |
| 2026-12-07 06:04:55 | Moragaswewa (Deduru Oya) | 3.96 | 🟢 Normal | -0.208 |  |
| 2026-12-07 06:04:38 | Urawa (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.079 |  |
| 2026-12-07 06:04:25 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.096 |  |
| 2026-12-07 06:04:14 | Pitabeddara (Nilwala Ganga) | 2.25 | 🟢 Normal | -0.149 |  |
| 2026-12-07 06:04:06 | Glencourse (Kelani Ganga) | 10.60 | 🟢 Normal | -10.125 |  |
| 2026-12-07 06:03:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | -0.100 |  |
| 2026-12-07 06:03:49 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:03:40 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 06:03:34 | Glencourse (Kelani Ganga) | 10.69 | 🟢 Normal | -10.125 |  |
| 2026-12-07 06:03:31 | Siyambalanduwa (Heda Oya) | 4.10 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-07 06:02:58 | Putupaula (Kalu Ganga) | 0.94 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-07 06:02:54 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:34 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-07 06:02:29 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:22 | Panadugama (Nilwala Ganga) | 6.16 | 🟠 Minor Flood | -0.050 |  |
| 2026-12-07 06:02:17 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-07 06:02:13 | Yaka Wewa (Ma Oya) | 0.76 | 🟢 Normal | -0.020 |  |
| 2026-12-07 06:02:08 | Moraketiya (Walawe Ganga) | 2.02 | 🟢 Normal | -0.060 |  |
| 2026-12-07 06:02:03 | Thaldena (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:01:36 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 06:01:34 | Giriulla (Maha Oya) | 2.68 | 🟢 Normal | -0.121 |  |
| 2026-12-07 06:01:05 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | -0.042 |  |
| 2026-12-07 06:00:43 | Manampitiya (Mahaweli Ganga) | 4.67 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 06:00:39 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 05:56:30 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 05:51:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.100 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 06:00:43 | Manampitiya (Mahaweli Ganga) | 4.67 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 06:02:22 | Panadugama (Nilwala Ganga) | 6.16 | 🟠 Minor Flood | -0.050 |  |
| 2026-12-07 06:01:36 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 06:05:58 | Thalgahagoda (Nilwala Ganga) | 1.61 | 🟡 Alert | -0.021 |  |
| 2026-12-07 06:06:59 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-07 06:05:30 | Kithulgala (Kelani Ganga) | 1.96 | 🟢 Normal | 0.687 | 🔺 Rising |
| 2026-12-07 06:08:21 | Peradeniya (Mahaweli Ganga) | 3.76 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-07 06:19:25 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.230 | 🔺 Rising |
| 2026-12-07 06:02:34 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-07 06:03:31 | Siyambalanduwa (Heda Oya) | 4.10 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-07 06:02:58 | Putupaula (Kalu Ganga) | 0.94 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-07 06:06:18 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 06:09:42 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 06:14:23 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 06:03:40 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 06:08:29 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:03:49 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:03 | Thaldena (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:29 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:54 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:17 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 06:08:29 | Hanwella (Kelani Ganga) | 2.50 | 🟢 Normal | -0.020 |  |
| 2026-12-07 06:02:13 | Yaka Wewa (Ma Oya) | 0.76 | 🟢 Normal | -0.020 |  |
| 2026-12-07 06:05:08 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.022 |  |
| 2026-12-07 06:10:15 | Holombuwa (Kelani Ganga) | 0.99 | 🟢 Normal | -0.028 |  |
| 2026-12-07 06:01:05 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | -0.042 |  |
| 2026-12-07 06:02:08 | Moraketiya (Walawe Ganga) | 2.02 | 🟢 Normal | -0.060 |  |
| 2026-12-07 06:05:18 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.071 |  |
| 2026-12-07 06:04:38 | Urawa (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.079 |  |
| 2026-12-07 06:04:25 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.096 |  |
| 2026-12-07 06:03:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.46 | 🟢 Normal | -0.100 |  |
| 2026-12-07 06:01:34 | Giriulla (Maha Oya) | 2.68 | 🟢 Normal | -0.121 |  |
| 2026-12-07 06:04:14 | Pitabeddara (Nilwala Ganga) | 2.25 | 🟢 Normal | -0.149 |  |
| 2026-12-07 06:14:40 | Thawalama (Gin Ganga) | 2.80 | 🟢 Normal | -0.155 |  |
| 2026-12-07 06:04:55 | Moragaswewa (Deduru Oya) | 3.96 | 🟢 Normal | -0.208 |  |
| 2026-12-07 06:05:35 | Badalgama (Maha Oya) | 4.05 | 🟢 Normal | -0.272 |  |
| 2026-12-07 06:04:06 | Glencourse (Kelani Ganga) | 10.60 | 🟢 Normal | -10.125 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)