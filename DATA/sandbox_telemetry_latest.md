# sandbox_telemetry_parse — 2026-12-16 22:20:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4077922 lines=8881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3976 |
| `process_role_sample` | 3976 |
| `store_fuse_start` | 919 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3976} |
| `chromeGpuPssKb` | {'int': 3976} |
| `chromeOtherPssKb` | {'int': 3976} |
| `chromeProcesses` | {'int': 3976} |
| `chromeProfiles` | {'int': 3976} |
| `chromeRendererMaxPssKb` | {'int': 3976} |
| `chromeRendererPssKb` | {'int': 3976} |
| `chromeRenderers` | {'int': 3976} |
| `chromeTabs` | {'int': 3976} |
| `chromeTabsProbedProfiles` | {'int': 3976} |
| `chromeUtilityPssKb` | {'int': 3976} |
| `desktopPssKb` | {'int': 3976} |
| `hostPssKb` | {'int': 3976} |
| `kind` | {'str': 3976} |
| `memAvailableKb` | {'int': 3976} |
| `memTotalKb` | {'int': 3976} |
| `otherPssKb` | {'int': 3976} |
| `processes` | {'int': 3976} |
| `pssFallbackProcesses` | {'int': 3976} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3976} |
| `boundedLogPssKb` | {'int': 3976} |
| `boxNodeOtherPssKb` | {'int': 3976} |
| `cookiePersistPssKb` | {'int': 3976} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3976} |
| `execDaemonWindowProcesses` | {'int': 3976} |
| `execDaemonWindowPssKb` | {'int': 3976} |
| `kind` | {'str': 3976} |
| `playwrightServerPssKb` | {'int': 3976} |
| `playwrightWorkerPssKb` | {'int': 3976} |
| `sandHostPssKb` | {'int': 3976} |
| `sessionSyncPssKb` | {'int': 3976} |
| `supervisorPssKb` | {'int': 3976} |
| `uaGovernorPssKb` | {'int': 3976} |
| `unrecognizedNodeProcesses` | {'int': 3976} |
| `unrecognizedNodePssKb` | {'int': 3976} |
| `webBotAuthPssKb` | {'int': 3976} |
| `windowRouterPssKb` | {'int': 3976} |
| `xfcePanelPssKb` | {'int': 3976} |
| `xvfbPssKb` | {'int': 3976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 919} |
| `kind` | {'str': 919} |
| `source` | {'str': 919} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3976 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
