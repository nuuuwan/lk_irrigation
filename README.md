# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_11:27:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,034 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 11:27:53 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -2.400 |  |
| 2026-12-16 11:27:23 | Baddegama (Gin Ganga) | 2.23 | 🟢 Normal | -2.400 |  |
| 2026-12-16 11:18:31 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:13:56 | Giriulla (Maha Oya) | 1.87 | 🟢 Normal | -0.044 |  |
| 2026-12-16 11:09:38 | Glencourse (Kelani Ganga) | 10.52 | 🟢 Normal | -0.054 |  |
| 2026-12-16 11:07:22 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -0.050 |  |
| 2026-12-16 11:07:17 | Panadugama (Nilwala Ganga) | 4.35 | 🟢 Normal | -0.018 |  |
| 2026-12-16 11:06:52 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:06:45 | Peradeniya (Mahaweli Ganga) | 3.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:05:35 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.030 |  |
| 2026-12-16 11:05:34 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.078 |  |
| 2026-12-16 11:04:51 | Moraketiya (Walawe Ganga) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-12-16 11:04:24 | Manampitiya (Mahaweli Ganga) | 2.94 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:04:21 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:04:11 | Putupaula (Kalu Ganga) | 1.29 | 🟢 Normal | -0.081 |  |
| 2026-12-16 11:04:05 | Moragaswewa (Deduru Oya) | 2.46 | 🟢 Normal | -0.047 |  |
| 2026-12-16 11:04:02 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:04:01 | Ellagawa (Kalu Ganga) | 6.44 | 🟢 Normal | -0.079 |  |
| 2026-12-16 11:03:26 | Thanthirimale (Malwathu Oya) | 2.28 | 🟢 Normal | -0.019 |  |
| 2026-12-16 11:03:21 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:03:06 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:03:04 | Rathnapura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.061 |  |
| 2026-12-16 11:03:02 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.080 |  |
| 2026-12-16 11:02:46 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:23 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:09 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-16 11:02:02 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.081 |  |
| 2026-12-16 11:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:01:53 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:01:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:28 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:27 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | -0.029 |  |
| 2026-12-16 11:01:20 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:16 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-16 11:00:37 | Weraganthota (Mahaweli Ganga) | -1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:00:30 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:00:10 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:59:39 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 11:01:28 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:00:10 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:46 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:04:02 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:59:39 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:23 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:04:21 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:06:45 | Peradeniya (Mahaweli Ganga) | 3.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:18:31 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:00:30 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:01:20 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 11:04:24 | Manampitiya (Mahaweli Ganga) | 2.94 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:03:21 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:03:02 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:01:55 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:00:37 | Weraganthota (Mahaweli Ganga) | -1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:06:52 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.010 |  |
| 2026-12-16 11:02:09 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-16 11:07:17 | Panadugama (Nilwala Ganga) | 4.35 | 🟢 Normal | -0.018 |  |
| 2026-12-16 11:03:26 | Thanthirimale (Malwathu Oya) | 2.28 | 🟢 Normal | -0.019 |  |
| 2026-12-16 11:01:16 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-16 11:01:53 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:03:06 | Horowpothana (Yan Oya) | 2.32 | 🟢 Normal | -0.022 |  |
| 2026-12-16 11:01:27 | Padiyathalawa (Maduru Oya) | 1.12 | 🟢 Normal | -0.029 |  |
| 2026-12-16 11:05:35 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.030 |  |
| 2026-12-16 11:13:56 | Giriulla (Maha Oya) | 1.87 | 🟢 Normal | -0.044 |  |
| 2026-12-16 11:04:05 | Moragaswewa (Deduru Oya) | 2.46 | 🟢 Normal | -0.047 |  |
| 2026-12-16 11:07:22 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -0.050 |  |
| 2026-12-16 11:04:51 | Moraketiya (Walawe Ganga) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-12-16 11:09:38 | Glencourse (Kelani Ganga) | 10.52 | 🟢 Normal | -0.054 |  |
| 2026-12-16 11:03:04 | Rathnapura (Kalu Ganga) | 2.07 | 🟢 Normal | -0.061 |  |
| 2026-12-16 11:05:34 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.078 |  |
| 2026-12-16 11:04:01 | Ellagawa (Kalu Ganga) | 6.44 | 🟢 Normal | -0.079 |  |
| 2026-12-16 11:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.080 |  |
| 2026-12-16 11:02:02 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.081 |  |
| 2026-12-16 11:04:11 | Putupaula (Kalu Ganga) | 1.29 | 🟢 Normal | -0.081 |  |
| 2026-12-16 11:27:53 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -2.400 |  |

## River Water Level Charts by Station

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)