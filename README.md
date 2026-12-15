# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_15:22:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,301 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 15:22:35 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:11:05 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.027 |  |
| 2026-12-15 15:10:06 | Panadugama (Nilwala Ganga) | 5.02 | 🟡 Alert | -0.076 |  |
| 2026-12-15 15:08:25 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-15 15:07:56 | Katharagama (Menik Ganga) | 0.00 | 🟢 Normal | -0.020 |  |
| 2026-12-15 15:07:49 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 15:07:14 | Urawa (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.029 |  |
| 2026-12-15 15:06:25 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.024 |  |
| 2026-12-15 15:05:53 | Glencourse (Kelani Ganga) | 10.98 | 🟢 Normal | -0.125 |  |
| 2026-12-15 15:05:27 | Rathnapura (Kalu Ganga) | 3.15 | 🟢 Normal | -0.153 |  |
| 2026-12-15 15:05:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:04:37 | Badalgama (Maha Oya) | 3.79 | 🟢 Normal | -0.123 |  |
| 2026-12-15 15:04:26 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.032 |  |
| 2026-12-15 15:04:17 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:04:03 | Hanwella (Kelani Ganga) | 3.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:03:53 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 15:03:41 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:03:20 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:03:11 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:03:07 | Hanwella (Kelani Ganga) | 3.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:57 | Giriulla (Maha Oya) | 2.43 | 🟢 Normal | -0.100 |  |
| 2026-12-15 15:02:53 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | -36.000 |  |
| 2026-12-15 15:02:52 | Galgamuwa (Mee Oya) | 1.06 | 🟢 Normal | -36.000 |  |
| 2026-12-15 15:02:52 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:02:48 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:33 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:26 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:23 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 15:02:15 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.070 |  |
| 2026-12-15 15:02:08 | Manampitiya (Mahaweli Ganga) | 3.26 | 🟡 Alert | -0.042 |  |
| 2026-12-15 15:01:53 | Ellagawa (Kalu Ganga) | 7.09 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 15:01:49 | Moragaswewa (Deduru Oya) | 3.76 | 🟢 Normal | -0.040 |  |
| 2026-12-15 15:01:41 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:01:30 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:01:22 | Weraganthota (Mahaweli Ganga) | -0.40 | 🟢 Normal | -0.257 |  |
| 2026-12-15 15:01:20 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-15 15:00:59 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.012 |  |
| 2026-12-15 15:00:19 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 14:22:59 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 15:02:08 | Manampitiya (Mahaweli Ganga) | 3.26 | 🟡 Alert | -0.042 |  |
| 2026-12-15 15:10:06 | Panadugama (Nilwala Ganga) | 5.02 | 🟡 Alert | -0.076 |  |
| 2026-12-15 15:01:20 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-15 15:08:25 | Putupaula (Kalu Ganga) | 0.93 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-15 15:03:53 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-15 15:02:23 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 15:01:53 | Ellagawa (Kalu Ganga) | 7.09 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 15:07:49 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 15:22:35 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:04:03 | Hanwella (Kelani Ganga) | 3.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:04:17 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:26 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:33 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:01:30 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:03:41 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:48 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:05:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:02:52 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:03:11 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:00:19 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:03:20 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:01:41 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:00:45 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 15:00:59 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.012 |  |
| 2026-12-15 15:07:56 | Katharagama (Menik Ganga) | 0.00 | 🟢 Normal | -0.020 |  |
| 2026-12-15 15:06:25 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.024 |  |
| 2026-12-15 15:11:05 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.027 |  |
| 2026-12-15 15:07:14 | Urawa (Nilwala Ganga) | 1.25 | 🟢 Normal | -0.029 |  |
| 2026-12-15 15:04:26 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.032 |  |
| 2026-12-15 15:01:49 | Moragaswewa (Deduru Oya) | 3.76 | 🟢 Normal | -0.040 |  |
| 2026-12-15 15:02:15 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.070 |  |
| 2026-12-15 15:02:57 | Giriulla (Maha Oya) | 2.43 | 🟢 Normal | -0.100 |  |
| 2026-12-15 15:04:37 | Badalgama (Maha Oya) | 3.79 | 🟢 Normal | -0.123 |  |
| 2026-12-15 15:05:53 | Glencourse (Kelani Ganga) | 10.98 | 🟢 Normal | -0.125 |  |
| 2026-12-15 15:05:27 | Rathnapura (Kalu Ganga) | 3.15 | 🟢 Normal | -0.153 |  |
| 2026-12-15 14:11:35 | Pitabeddara (Nilwala Ganga) | 1.71 | 🟢 Normal | -0.227 |  |
| 2026-12-15 15:01:22 | Weraganthota (Mahaweli Ganga) | -0.40 | 🟢 Normal | -0.257 |  |
| 2026-12-15 15:02:53 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)