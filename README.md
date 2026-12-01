# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_12:11:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,638 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 12:11:18 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:10:15 | Magura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.105 |  |
| 2026-12-01 12:07:49 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:07:44 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.029 |  |
| 2026-12-01 12:07:18 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-01 12:07:14 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:06:06 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:05:50 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:05:48 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:04:26 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:04:25 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.071 |  |
| 2026-12-01 12:04:18 | Moraketiya (Walawe Ganga) | 1.23 | 🟢 Normal | -0.053 |  |
| 2026-12-01 12:03:42 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:03:33 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:03:16 | Panadugama (Nilwala Ganga) | 4.62 | 🟢 Normal | -0.049 |  |
| 2026-12-01 12:03:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.56 | 🟢 Normal | -0.020 |  |
| 2026-12-01 12:03:12 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:02:56 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:02:33 | Manampitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 12:02:19 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:02:18 | Dunamale (Aththanagalu Oya) | 2.05 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:02:14 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.061 |  |
| 2026-12-01 12:02:10 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:56 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:49 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:01:44 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.020 |  |
| 2026-12-01 12:01:41 | Moragaswewa (Deduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:32 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:21 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:17 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:15 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | -0.061 |  |
| 2026-12-01 12:00:51 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:00:50 | Pitabeddara (Nilwala Ganga) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-01 12:00:36 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:00:25 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.075 |  |
| 2026-12-01 12:00:24 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:00:15 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.011 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 12:02:33 | Manampitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 12:00:15 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-01 12:02:10 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:56 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:00:24 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:41 | Moragaswewa (Deduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:03:42 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:02:19 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:03:12 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:17 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:04:26 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:05:48 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:07:14 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:32 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:03:33 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:11:18 | Badalgama (Maha Oya) | 2.69 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:06:06 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:01:21 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:07:49 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:00:36 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 12:07:18 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.009 |  |
| 2026-12-01 11:11:46 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-12-01 12:05:50 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:02:56 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:00:51 | Thanthirimale (Malwathu Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:01:49 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:02:18 | Dunamale (Aththanagalu Oya) | 2.05 | 🟢 Normal | -0.010 |  |
| 2026-12-01 12:03:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.56 | 🟢 Normal | -0.020 |  |
| 2026-12-01 12:00:50 | Pitabeddara (Nilwala Ganga) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-01 12:01:44 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.020 |  |
| 2026-12-01 12:07:44 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.029 |  |
| 2026-12-01 11:07:43 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.033 |  |
| 2026-12-01 12:03:16 | Panadugama (Nilwala Ganga) | 4.62 | 🟢 Normal | -0.049 |  |
| 2026-12-01 12:04:18 | Moraketiya (Walawe Ganga) | 1.23 | 🟢 Normal | -0.053 |  |
| 2026-12-01 12:01:15 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | -0.061 |  |
| 2026-12-01 12:02:14 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.061 |  |
| 2026-12-01 12:04:25 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.071 |  |
| 2026-12-01 12:00:25 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.075 |  |
| 2026-12-01 12:10:15 | Magura (Kalu Ganga) | 2.18 | 🟢 Normal | -0.105 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)