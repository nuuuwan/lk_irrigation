# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_13:03:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,129 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 13:03:13 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:06 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:01 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | -0.020 |  |
| 2026-12-06 13:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.52 | 🟢 Normal | -0.187 |  |
| 2026-12-06 13:02:22 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:02:22 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | 5.615 | 🔺 Rising |
| 2026-12-06 13:02:21 | Weraganthota (Mahaweli Ganga) | 0.47 | 🟢 Normal | -0.213 |  |
| 2026-12-06 13:02:19 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:58 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 13:01:51 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:04 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 13:00:47 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:00:21 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-06 12:46:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.57 | 🟢 Normal | -0.187 |  |
| 2026-12-06 12:29:04 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 12:04:13 | Manampitiya (Mahaweli Ganga) | 4.27 | 🟡 Alert | 0.000 |  |
| 2026-12-06 12:29:04 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 13:02:22 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | 5.615 | 🔺 Rising |
| 2026-12-06 12:06:51 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.274 | 🔺 Rising |
| 2026-12-06 12:10:12 | Padiyathalawa (Maduru Oya) | 2.10 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-06 12:06:57 | Horowpothana (Yan Oya) | 5.35 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-06 12:01:25 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-06 13:01:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 12:09:26 | Glencourse (Kelani Ganga) | 9.81 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-06 13:01:58 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 12:07:27 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 12:04:49 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-06 12:02:52 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 12:07:19 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 13:03:13 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:51 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:02:19 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:06 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:00:21 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-06 12:02:24 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:04 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-06 12:01:00 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:00:47 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 12:03:26 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:02:22 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-06 12:02:08 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-06 12:02:37 | Dunamale (Aththanagalu Oya) | 1.91 | 🟢 Normal | -0.011 |  |
| 2026-12-06 12:04:04 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.012 |  |
| 2026-12-06 12:01:56 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-12-06 13:03:01 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | -0.020 |  |
| 2026-12-06 12:07:56 | Magura (Kalu Ganga) | 2.09 | 🟢 Normal | -0.024 |  |
| 2026-12-06 12:08:18 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.028 |  |
| 2026-12-06 12:02:09 | Pitabeddara (Nilwala Ganga) | 1.50 | 🟢 Normal | -0.030 |  |
| 2026-12-06 12:04:55 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | -0.032 |  |
| 2026-12-06 12:04:23 | Rathnapura (Kalu Ganga) | 1.54 | 🟢 Normal | -0.044 |  |
| 2026-12-06 12:04:35 | Panadugama (Nilwala Ganga) | 4.60 | 🟢 Normal | -0.050 |  |
| 2026-12-06 12:01:15 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.051 |  |
| 2026-12-06 13:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.52 | 🟢 Normal | -0.187 |  |
| 2026-12-06 13:02:21 | Weraganthota (Mahaweli Ganga) | 0.47 | 🟢 Normal | -0.213 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)