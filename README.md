# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_15:25:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,405 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 15:25:32 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.008 |  |
| 2026-12-14 15:20:44 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:17:21 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:11:39 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.009 |  |
| 2026-12-14 15:10:10 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:09:54 | Manampitiya (Mahaweli Ganga) | 3.48 | 🟡 Alert | -0.019 |  |
| 2026-12-14 15:07:41 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:14 | Galgamuwa (Mee Oya) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-14 15:07:13 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:05 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:03 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-14 15:06:46 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.021 |  |
| 2026-12-14 15:06:13 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:05:44 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.039 |  |
| 2026-12-14 15:05:38 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:05:22 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-14 15:05:02 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:04:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.92 | 🟢 Normal | -0.086 |  |
| 2026-12-14 15:04:53 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | -0.029 |  |
| 2026-12-14 15:04:43 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:04:28 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:03:56 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:03:29 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 15:03:06 | Weraganthota (Mahaweli Ganga) | -0.58 | 🟢 Normal | -0.837 |  |
| 2026-12-14 15:03:03 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:02:58 | Thanthirimale (Malwathu Oya) | 2.52 | 🟢 Normal | -0.011 |  |
| 2026-12-14 15:02:46 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | -0.030 |  |
| 2026-12-14 15:02:32 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.013 |  |
| 2026-12-14 15:02:31 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:27 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:11 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.033 |  |
| 2026-12-14 15:02:10 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:08 | Thanamalwila (Kirindi Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:05 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:01:39 | Giriulla (Maha Oya) | 2.04 | 🟢 Normal | -0.050 |  |
| 2026-12-14 15:01:34 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:01:33 | Moragaswewa (Deduru Oya) | 4.06 | 🟢 Normal | -0.021 |  |
| 2026-12-14 15:01:22 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-14 15:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:00:49 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:00:12 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 15:09:54 | Manampitiya (Mahaweli Ganga) | 3.48 | 🟡 Alert | -0.019 |  |
| 2026-12-14 15:01:22 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-14 15:07:03 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-14 15:03:29 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-14 15:04:43 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:01:34 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:05:38 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:20:44 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:05 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:00:12 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:13 | Dunamale (Aththanagalu Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:06:13 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:17:21 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:07:41 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 15:25:32 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.008 |  |
| 2026-12-14 15:11:39 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.009 |  |
| 2026-12-14 15:05:02 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:08 | Thanamalwila (Kirindi Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:31 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:27 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:05 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:04:28 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:00:49 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:03:56 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:10 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-14 15:02:58 | Thanthirimale (Malwathu Oya) | 2.52 | 🟢 Normal | -0.011 |  |
| 2026-12-14 15:07:14 | Galgamuwa (Mee Oya) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-14 15:02:32 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.013 |  |
| 2026-12-14 15:05:22 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-14 15:01:33 | Moragaswewa (Deduru Oya) | 4.06 | 🟢 Normal | -0.021 |  |
| 2026-12-14 15:06:46 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.021 |  |
| 2026-12-14 15:04:53 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | -0.029 |  |
| 2026-12-14 15:02:46 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | -0.030 |  |
| 2026-12-14 15:02:11 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.033 |  |
| 2026-12-14 15:05:44 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.039 |  |
| 2026-12-14 15:01:39 | Giriulla (Maha Oya) | 2.04 | 🟢 Normal | -0.050 |  |
| 2026-12-14 15:04:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.92 | 🟢 Normal | -0.086 |  |
| 2026-12-14 15:03:06 | Weraganthota (Mahaweli Ganga) | -0.58 | 🟢 Normal | -0.837 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)