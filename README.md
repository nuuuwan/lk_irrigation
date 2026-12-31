# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_02:02:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,022 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moraketiya — Major Flood
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 02:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 02:02:52 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | -0.059 |  |
| 2027-01-01 02:02:43 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:37 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:21 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.032 |  |
| 2027-01-01 02:02:02 | Nakkala (Kumbukkan Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:53 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:45 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:32 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.022 |  |
| 2027-01-01 02:01:23 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:22 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | -0.012 |  |
| 2027-01-01 02:01:17 | Moraketiya (Walawe Ganga) | 7.01 | 🔴 Major Flood | 17.017 | 🔺 Rising |
| 2027-01-01 02:00:44 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:00:21 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:42:54 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 17.017 | 🔺 Rising |
| 2027-01-01 01:31:14 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | -0.022 |  |
| 2027-01-01 01:27:14 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 02:01:17 | Moraketiya (Walawe Ganga) | 7.01 | 🔴 Major Flood | 17.017 | 🔺 Rising |
| 2027-01-01 01:11:55 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.578 | 🔺 Rising |
| 2027-01-01 01:03:56 | Thawalama (Gin Ganga) | 2.43 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2027-01-01 02:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 00:00:25 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-01 01:07:55 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 02:00:21 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:59 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:37 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:03:23 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:43 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:53 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:04:38 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:04:23 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:05:25 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:03:52 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:04:33 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:00:44 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:05:51 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:45 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:03:04 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:09:44 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2027-01-01 01:07:00 | Panadugama (Nilwala Ganga) | 3.01 | 🟢 Normal | -0.010 |  |
| 2027-01-01 01:05:00 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:02:02 | Nakkala (Kumbukkan Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:23 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:22 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | -0.012 |  |
| 2027-01-01 01:06:04 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | -0.019 |  |
| 2027-01-01 01:31:14 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | -0.022 |  |
| 2027-01-01 02:01:32 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.022 |  |
| 2027-01-01 02:02:21 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.032 |  |
| 2027-01-01 00:07:01 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.053 |  |
| 2027-01-01 02:02:52 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | -0.059 |  |
| 2027-01-01 01:02:31 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.132 |  |
| 2027-01-01 01:16:35 | Dunamale (Aththanagalu Oya) | 1.18 | 🟢 Normal | -0.267 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)