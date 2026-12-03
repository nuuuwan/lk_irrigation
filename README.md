# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_11:16:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,384 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 11:16:34 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:14:56 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | -0.036 |  |
| 2026-12-03 11:13:20 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.045 |  |
| 2026-12-03 11:11:23 | Horowpothana (Yan Oya) | 4.67 | 🟢 Normal | -0.026 |  |
| 2026-12-03 11:11:20 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | -0.008 |  |
| 2026-12-03 11:10:09 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.055 |  |
| 2026-12-03 11:08:19 | Magura (Kalu Ganga) | 3.09 | 🟢 Normal | -0.124 |  |
| 2026-12-03 11:08:17 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:08:15 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:07:32 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | -0.107 |  |
| 2026-12-03 11:07:18 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:06:42 | Thanamalwila (Kirindi Oya) | 1.53 | 🟢 Normal | -0.061 |  |
| 2026-12-03 11:06:19 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 11:06:07 | Glencourse (Kelani Ganga) | 10.43 | 🟢 Normal | -0.054 |  |
| 2026-12-03 11:04:39 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 11:04:37 | Dunamale (Aththanagalu Oya) | 3.40 | 🟡 Alert | -0.067 |  |
| 2026-12-03 11:04:22 | Pitabeddara (Nilwala Ganga) | 1.63 | 🟢 Normal | -0.048 |  |
| 2026-12-03 11:04:11 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-03 11:03:59 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.050 |  |
| 2026-12-03 11:03:44 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 11:03:27 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.023 |  |
| 2026-12-03 11:03:16 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.020 |  |
| 2026-12-03 11:03:11 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:02:45 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:02:41 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | -0.150 |  |
| 2026-12-03 11:02:21 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:02:02 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:01:47 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-03 11:01:42 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | -0.031 |  |
| 2026-12-03 11:01:40 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-03 11:01:37 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:01:28 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.032 |  |
| 2026-12-03 11:01:26 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-03 11:01:25 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | -0.021 |  |
| 2026-12-03 11:01:11 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 11:01:11 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | -0.029 |  |
| 2026-12-03 11:01:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.87 | 🟢 Normal | -0.012 |  |
| 2026-12-03 11:01:09 | Giriulla (Maha Oya) | 2.48 | 🟢 Normal | -0.082 |  |
| 2026-12-03 11:01:05 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.065 |  |
| 2026-12-03 11:01:01 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:00:25 | Weraganthota (Mahaweli Ganga) | -1.84 | 🟢 Normal | -0.033 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 11:14:56 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | -0.036 |  |
| 2026-12-03 11:04:37 | Dunamale (Aththanagalu Oya) | 3.40 | 🟡 Alert | -0.067 |  |
| 2026-12-03 11:01:40 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-03 11:03:44 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 11:06:19 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 11:01:11 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-03 11:04:39 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 11:02:02 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:08:15 | Nakkala (Kumbukkan Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-03 10:55:43 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:08:17 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:02:21 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:01:01 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:03:11 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:16:34 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-03 11:11:20 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | -0.008 |  |
| 2026-12-03 11:01:26 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-03 11:01:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.87 | 🟢 Normal | -0.012 |  |
| 2026-12-03 11:03:16 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.020 |  |
| 2026-12-03 11:01:47 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-03 11:01:25 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | -0.021 |  |
| 2026-12-03 11:03:27 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.023 |  |
| 2026-12-03 11:11:23 | Horowpothana (Yan Oya) | 4.67 | 🟢 Normal | -0.026 |  |
| 2026-12-03 11:01:11 | Baddegama (Gin Ganga) | 2.65 | 🟢 Normal | -0.029 |  |
| 2026-12-03 11:01:42 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | -0.031 |  |
| 2026-12-03 11:01:28 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.032 |  |
| 2026-12-03 11:00:25 | Weraganthota (Mahaweli Ganga) | -1.84 | 🟢 Normal | -0.033 |  |
| 2026-12-03 11:13:20 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.045 |  |
| 2026-12-03 11:04:22 | Pitabeddara (Nilwala Ganga) | 1.63 | 🟢 Normal | -0.048 |  |
| 2026-12-03 11:03:59 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | -0.050 |  |
| 2026-12-03 11:06:07 | Glencourse (Kelani Ganga) | 10.43 | 🟢 Normal | -0.054 |  |
| 2026-12-03 11:10:09 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.055 |  |
| 2026-12-03 11:06:42 | Thanamalwila (Kirindi Oya) | 1.53 | 🟢 Normal | -0.061 |  |
| 2026-12-03 11:01:05 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.065 |  |
| 2026-12-03 11:01:09 | Giriulla (Maha Oya) | 2.48 | 🟢 Normal | -0.082 |  |
| 2026-12-03 11:04:11 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-03 11:07:32 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | -0.107 |  |
| 2026-12-03 11:08:19 | Magura (Kalu Ganga) | 3.09 | 🟢 Normal | -0.124 |  |
| 2026-12-03 11:02:41 | Hanwella (Kelani Ganga) | 2.96 | 🟢 Normal | -0.150 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)