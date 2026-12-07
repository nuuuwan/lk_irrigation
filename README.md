# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_07:04:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,814 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **26** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 07:04:07 | Thaldena (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-12-07 07:04:06 | Pitabeddara (Nilwala Ganga) | 2.10 | 🟢 Normal | -0.150 |  |
| 2026-12-07 07:04:03 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | -0.049 |  |
| 2026-12-07 07:03:47 | Weraganthota (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-07 07:03:44 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 07:03:28 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-07 07:03:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.41 | 🟢 Normal | -0.051 |  |
| 2026-12-07 07:03:08 | Hanwella (Kelani Ganga) | 2.47 | 🟢 Normal | -0.033 |  |
| 2026-12-07 07:03:02 | Nakkala (Kumbukkan Oya) | 2.34 | 🟢 Normal | -0.097 |  |
| 2026-12-07 07:02:58 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.062 |  |
| 2026-12-07 07:02:53 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 07:02:46 | Siyambalanduwa (Heda Oya) | 3.88 | 🟢 Normal | -0.223 |  |
| 2026-12-07 07:02:45 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | -0.089 |  |
| 2026-12-07 07:02:16 | Giriulla (Maha Oya) | 2.60 | 🟢 Normal | -0.079 |  |
| 2026-12-07 07:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-07 07:02:02 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | -0.084 |  |
| 2026-12-07 07:01:55 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 07:01:37 | Yaka Wewa (Ma Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-07 07:01:35 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 07:01:10 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | -0.005 |  |
| 2026-12-07 07:01:10 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.065 |  |
| 2026-12-07 07:00:48 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 07:00:38 | Galgamuwa (Mee Oya) | 1.18 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 07:00:33 | Thalgahagoda (Nilwala Ganga) | 1.64 | 🟡 Alert | 0.033 | 🔺 Rising |
| 2026-12-07 06:59:59 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:36:35 | Galgamuwa (Mee Oya) | 1.16 | 🟢 Normal | 0.050 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 06:00:43 | Manampitiya (Mahaweli Ganga) | 4.67 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 06:02:22 | Panadugama (Nilwala Ganga) | 6.16 | 🟠 Minor Flood | -0.050 |  |
| 2026-12-07 07:00:33 | Thalgahagoda (Nilwala Ganga) | 1.64 | 🟡 Alert | 0.033 | 🔺 Rising |
| 2026-12-07 06:01:36 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 06:06:59 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-07 06:08:21 | Peradeniya (Mahaweli Ganga) | 3.76 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-07 07:03:28 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-07 07:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-07 07:03:47 | Weraganthota (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-07 07:00:38 | Galgamuwa (Mee Oya) | 1.18 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 07:03:44 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 07:01:35 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 06:14:23 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 07:01:55 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 07:01:37 | Yaka Wewa (Ma Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:08:29 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:59:59 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 07:02:53 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 06:02:29 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-07 07:00:48 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 07:01:10 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | -0.005 |  |
| 2026-12-07 07:04:07 | Thaldena (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.019 |  |
| 2026-12-07 06:05:08 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.022 |  |
| 2026-12-07 06:10:15 | Holombuwa (Kelani Ganga) | 0.99 | 🟢 Normal | -0.028 |  |
| 2026-12-07 07:03:08 | Hanwella (Kelani Ganga) | 2.47 | 🟢 Normal | -0.033 |  |
| 2026-12-07 07:04:03 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | -0.049 |  |
| 2026-12-07 07:03:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.41 | 🟢 Normal | -0.051 |  |
| 2026-12-07 07:02:58 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.062 |  |
| 2026-12-07 07:01:10 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.065 |  |
| 2026-12-07 06:04:38 | Urawa (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.079 |  |
| 2026-12-07 07:02:16 | Giriulla (Maha Oya) | 2.60 | 🟢 Normal | -0.079 |  |
| 2026-12-07 07:02:02 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | -0.084 |  |
| 2026-12-07 07:02:45 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | -0.089 |  |
| 2026-12-07 07:03:02 | Nakkala (Kumbukkan Oya) | 2.34 | 🟢 Normal | -0.097 |  |
| 2026-12-07 07:04:06 | Pitabeddara (Nilwala Ganga) | 2.10 | 🟢 Normal | -0.150 |  |
| 2026-12-07 06:14:40 | Thawalama (Gin Ganga) | 2.80 | 🟢 Normal | -0.155 |  |
| 2026-12-07 07:02:46 | Siyambalanduwa (Heda Oya) | 3.88 | 🟢 Normal | -0.223 |  |
| 2026-12-07 06:05:35 | Badalgama (Maha Oya) | 4.05 | 🟢 Normal | -0.272 |  |
| 2026-12-07 06:04:06 | Glencourse (Kelani Ganga) | 10.60 | 🟢 Normal | -10.125 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)