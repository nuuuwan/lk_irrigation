# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_02:31:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,465 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 02:31:49 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.000 |  |
| 2026-11-29 02:12:49 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-11-29 02:12:35 | Urawa (Nilwala Ganga) | 1.20 | 🟢 Normal | -3.600 |  |
| 2026-11-29 02:12:05 | Urawa (Nilwala Ganga) | 1.23 | 🟢 Normal | -3.600 |  |
| 2026-11-29 02:07:33 | Hanwella (Kelani Ganga) | 2.93 | 🟢 Normal | -0.019 |  |
| 2026-11-29 02:06:54 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:06:47 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.185 | 🔺 Rising |
| 2026-11-29 02:06:09 | Holombuwa (Kelani Ganga) | 1.01 | 🟢 Normal | -0.021 |  |
| 2026-11-29 02:05:31 | Dunamale (Aththanagalu Oya) | 3.70 | 🟡 Alert | -0.019 |  |
| 2026-11-29 02:05:10 | Giriulla (Maha Oya) | 2.00 | 🟢 Normal | -0.048 |  |
| 2026-11-29 02:04:14 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.235 |  |
| 2026-11-29 02:04:08 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.019 |  |
| 2026-11-29 02:03:53 | Deraniyagala (Kelani Ganga) | 1.33 | 🟢 Normal | -0.169 |  |
| 2026-11-29 02:03:38 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-29 02:03:11 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 02:03:10 | Baddegama (Gin Ganga) | 2.49 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-11-29 02:03:05 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:02:48 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | -0.035 |  |
| 2026-11-29 02:02:43 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:02:09 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:02:08 | Kuda Oya (Kirindi Oya) | 2.11 | 🟢 Normal | -0.020 |  |
| 2026-11-29 02:02:05 | Moragaswewa (Deduru Oya) | 1.64 | 🟢 Normal | -0.059 |  |
| 2026-11-29 02:01:43 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:01:26 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:01:18 | Ellagawa (Kalu Ganga) | 6.34 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-11-29 02:01:13 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:01:00 | Manampitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:00:58 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.102 |  |
| 2026-11-29 02:00:15 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 02:12:49 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | 0.029 | 🔺 Rising |
| 2026-11-29 02:31:49 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.000 |  |
| 2026-11-29 01:03:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.07 | 🟡 Alert | 0.000 |  |
| 2026-11-29 02:05:31 | Dunamale (Aththanagalu Oya) | 3.70 | 🟡 Alert | -0.019 |  |
| 2026-11-29 01:09:33 | Rathnapura (Kalu Ganga) | 4.37 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-11-29 02:06:47 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.185 | 🔺 Rising |
| 2026-11-29 00:00:58 | Thawalama (Gin Ganga) | 2.87 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-29 02:03:38 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-11-29 00:06:59 | Pitabeddara (Nilwala Ganga) | 2.04 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-11-29 02:03:10 | Baddegama (Gin Ganga) | 2.49 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-11-29 02:01:18 | Ellagawa (Kalu Ganga) | 6.34 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-11-28 18:01:41 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 02:03:11 | Nakkala (Kumbukkan Oya) | 0.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 02:01:13 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:03:05 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:01:26 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:01:43 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:00:15 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:06:54 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:01:00 | Manampitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 02:02:09 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-11-29 01:26:08 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.007 |  |
| 2026-11-29 01:05:17 | Thanamalwila (Kirindi Oya) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-11-29 02:07:33 | Hanwella (Kelani Ganga) | 2.93 | 🟢 Normal | -0.019 |  |
| 2026-11-29 02:04:08 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.019 |  |
| 2026-11-29 02:02:08 | Kuda Oya (Kirindi Oya) | 2.11 | 🟢 Normal | -0.020 |  |
| 2026-11-29 02:06:09 | Holombuwa (Kelani Ganga) | 1.01 | 🟢 Normal | -0.021 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-28 18:03:29 | Weraganthota (Mahaweli Ganga) | -1.52 | 🟢 Normal | -0.030 |  |
| 2026-11-29 02:02:48 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | -0.035 |  |
| 2026-11-29 01:22:11 | Magura (Kalu Ganga) | 3.90 | 🟢 Normal | -0.039 |  |
| 2026-11-29 01:13:17 | Putupaula (Kalu Ganga) | 1.45 | 🟢 Normal | -0.043 |  |
| 2026-11-29 02:05:10 | Giriulla (Maha Oya) | 2.00 | 🟢 Normal | -0.048 |  |
| 2026-11-29 02:02:05 | Moragaswewa (Deduru Oya) | 1.64 | 🟢 Normal | -0.059 |  |
| 2026-11-29 02:00:58 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.102 |  |
| 2026-11-29 02:03:53 | Deraniyagala (Kelani Ganga) | 1.33 | 🟢 Normal | -0.169 |  |
| 2026-11-29 02:04:14 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.235 |  |
| 2026-11-29 02:12:35 | Urawa (Nilwala Ganga) | 1.20 | 🟢 Normal | -3.600 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)