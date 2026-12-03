# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_20:27:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,738 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 20:27:00 | Magura (Kalu Ganga) | 3.86 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-03 20:26:46 | Urawa (Nilwala Ganga) | 1.17 | 🟢 Normal | 162.000 | 🔺 Rising |
| 2026-12-03 20:26:44 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | 162.000 | 🔺 Rising |
| 2026-12-03 20:18:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-03 20:18:08 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 20:15:58 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:13:54 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-03 20:13:50 | Panadugama (Nilwala Ganga) | 5.41 | 🟡 Alert | 0.058 | 🔺 Rising |
| 2026-12-03 20:09:07 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 20:08:52 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:08:41 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-03 20:07:37 | Thalgahagoda (Nilwala Ganga) | 1.43 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-03 20:07:14 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 20:06:45 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-03 20:06:31 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.019 |  |
| 2026-12-03 20:06:23 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | -0.010 |  |
| 2026-12-03 20:06:19 | Horowpothana (Yan Oya) | 4.18 | 🟢 Normal | -0.065 |  |
| 2026-12-03 20:05:58 | Yaka Wewa (Ma Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:05:46 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 20:05:37 | Badalgama (Maha Oya) | 3.33 | 🟢 Normal | -0.030 |  |
| 2026-12-03 20:05:33 | Siyambalanduwa (Heda Oya) | 1.61 | 🟢 Normal | 0.351 | 🔺 Rising |
| 2026-12-03 20:05:31 | Rathnapura (Kalu Ganga) | 1.98 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-03 20:05:04 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-03 20:04:18 | Pitabeddara (Nilwala Ganga) | 2.12 | 🟢 Normal | -0.057 |  |
| 2026-12-03 20:04:07 | Hanwella (Kelani Ganga) | 2.65 | 🟢 Normal | 0.179 | 🔺 Rising |
| 2026-12-03 20:04:02 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:03:52 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:03:35 | Glencourse (Kelani Ganga) | 11.38 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 20:03:22 | Putupaula (Kalu Ganga) | 1.19 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 20:03:15 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.158 |  |
| 2026-12-03 20:03:05 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-03 20:02:43 | Nakkala (Kumbukkan Oya) | 2.03 | 🟢 Normal | 0.878 | 🔺 Rising |
| 2026-12-03 20:02:28 | Dunamale (Aththanagalu Oya) | 3.16 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:01:13 | Ellagawa (Kalu Ganga) | 5.86 | 🟢 Normal | -0.020 |  |
| 2026-12-03 20:01:09 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:01:04 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:00:36 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.097 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 20:13:50 | Panadugama (Nilwala Ganga) | 5.41 | 🟡 Alert | 0.058 | 🔺 Rising |
| 2026-12-03 20:07:37 | Thalgahagoda (Nilwala Ganga) | 1.43 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-03 20:26:46 | Urawa (Nilwala Ganga) | 1.17 | 🟢 Normal | 162.000 | 🔺 Rising |
| 2026-12-03 19:09:09 | Thawalama (Gin Ganga) | 3.49 | 🟢 Normal | 1.126 | 🔺 Rising |
| 2026-12-03 20:02:43 | Nakkala (Kumbukkan Oya) | 2.03 | 🟢 Normal | 0.878 | 🔺 Rising |
| 2026-12-03 20:05:33 | Siyambalanduwa (Heda Oya) | 1.61 | 🟢 Normal | 0.351 | 🔺 Rising |
| 2026-12-03 20:27:00 | Magura (Kalu Ganga) | 3.86 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-03 20:04:07 | Hanwella (Kelani Ganga) | 2.65 | 🟢 Normal | 0.179 | 🔺 Rising |
| 2026-12-03 20:05:31 | Rathnapura (Kalu Ganga) | 1.98 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-03 20:00:36 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-03 20:09:07 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 20:06:45 | Moragaswewa (Deduru Oya) | 0.51 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-03 20:03:05 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-03 20:03:35 | Glencourse (Kelani Ganga) | 11.38 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 20:05:46 | Peradeniya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-03 20:13:54 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-03 20:18:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-03 20:03:22 | Putupaula (Kalu Ganga) | 1.19 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 20:07:14 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 20:18:08 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 20:05:58 | Yaka Wewa (Ma Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:08:52 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:15:58 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:01:04 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:01:09 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:02:28 | Dunamale (Aththanagalu Oya) | 3.16 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:03:52 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-03 20:05:04 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-03 20:08:41 | Giriulla (Maha Oya) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-03 20:06:23 | Katharagama (Menik Ganga) | 0.01 | 🟢 Normal | -0.010 |  |
| 2026-12-03 20:06:31 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.019 |  |
| 2026-12-03 20:01:13 | Ellagawa (Kalu Ganga) | 5.86 | 🟢 Normal | -0.020 |  |
| 2026-12-03 20:05:37 | Badalgama (Maha Oya) | 3.33 | 🟢 Normal | -0.030 |  |
| 2026-12-03 20:04:18 | Pitabeddara (Nilwala Ganga) | 2.12 | 🟢 Normal | -0.057 |  |
| 2026-12-03 20:06:19 | Horowpothana (Yan Oya) | 4.18 | 🟢 Normal | -0.065 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-03 20:03:15 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | -0.158 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)