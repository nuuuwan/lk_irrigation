# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_06:12:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,591 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 06:12:17 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-28 06:12:16 | Baddegama (Gin Ganga) | 1.89 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-28 06:10:58 | Panadugama (Nilwala Ganga) | 3.00 | 🟢 Normal | -4.500 |  |
| 2026-12-28 06:10:34 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | -4.500 |  |
| 2026-12-28 06:10:06 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:09:19 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.009 |  |
| 2026-12-28 06:09:17 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:08:46 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-28 06:08:44 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-28 06:07:10 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:55 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.48 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-28 06:05:36 | Urawa (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:05:25 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.061 |  |
| 2026-12-28 06:05:17 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:11 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | -0.029 |  |
| 2026-12-28 06:05:07 | Badalgama (Maha Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:05:07 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:05 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:00 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.059 |  |
| 2026-12-28 06:04:05 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | -0.065 |  |
| 2026-12-28 06:04:04 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.081 |  |
| 2026-12-28 06:03:50 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:03:37 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.005 |  |
| 2026-12-28 06:02:56 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:02:48 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-28 06:02:48 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:02:34 | Glencourse (Kelani Ganga) | 9.62 | 🟢 Normal | -0.110 |  |
| 2026-12-28 06:02:19 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.160 |  |
| 2026-12-28 06:02:16 | Dunamale (Aththanagalu Oya) | 0.99 | 🟢 Normal | -0.025 |  |
| 2026-12-28 06:02:01 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 06:01:55 | Peradeniya (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.059 |  |
| 2026-12-28 06:01:55 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:01:41 | Weraganthota (Mahaweli Ganga) | -1.12 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-28 06:01:30 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:01:16 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.013 |  |
| 2026-12-28 06:00:45 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:00:39 | Magura (Kalu Ganga) | 3.88 | 🟢 Normal | 0.068 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 06:12:17 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-28 06:05:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.48 | 🟢 Normal | 0.242 | 🔺 Rising |
| 2026-12-28 06:08:46 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-28 06:02:48 | Putupaula (Kalu Ganga) | 1.05 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-28 06:00:39 | Magura (Kalu Ganga) | 3.88 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-28 06:08:44 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-28 05:00:09 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-28 06:02:01 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 06:01:41 | Weraganthota (Mahaweli Ganga) | -1.12 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-28 06:01:55 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:07 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:01:30 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:05 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:55 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:03:50 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:07:10 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:09:17 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:02:56 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:05:17 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:10:06 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 06:03:37 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.005 |  |
| 2026-12-28 06:09:19 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.009 |  |
| 2026-12-28 06:05:07 | Badalgama (Maha Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:05:36 | Urawa (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:00:45 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-28 06:01:16 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.013 |  |
| 2026-12-28 06:02:16 | Dunamale (Aththanagalu Oya) | 0.99 | 🟢 Normal | -0.025 |  |
| 2026-12-28 06:05:11 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | -0.029 |  |
| 2026-12-28 06:05:00 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.059 |  |
| 2026-12-28 06:01:55 | Peradeniya (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.059 |  |
| 2026-12-28 06:05:25 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.061 |  |
| 2026-12-28 06:04:05 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | -0.065 |  |
| 2026-12-28 06:04:04 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.081 |  |
| 2026-12-28 06:02:34 | Glencourse (Kelani Ganga) | 9.62 | 🟢 Normal | -0.110 |  |
| 2026-12-28 06:02:19 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.160 |  |
| 2026-12-28 06:10:58 | Panadugama (Nilwala Ganga) | 3.00 | 🟢 Normal | -4.500 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)