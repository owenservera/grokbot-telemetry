# sandbox_telemetry_parse — 2026-12-17 14:38:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4837915 lines=10506
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4717 |
| `process_role_sample` | 4717 |
| `store_fuse_start` | 1062 |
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
| `chromeBrowserPssKb` | {'int': 4717} |
| `chromeGpuPssKb` | {'int': 4717} |
| `chromeOtherPssKb` | {'int': 4717} |
| `chromeProcesses` | {'int': 4717} |
| `chromeProfiles` | {'int': 4717} |
| `chromeRendererMaxPssKb` | {'int': 4717} |
| `chromeRendererPssKb` | {'int': 4717} |
| `chromeRenderers` | {'int': 4717} |
| `chromeTabs` | {'int': 4717} |
| `chromeTabsProbedProfiles` | {'int': 4717} |
| `chromeUtilityPssKb` | {'int': 4717} |
| `desktopPssKb` | {'int': 4717} |
| `hostPssKb` | {'int': 4717} |
| `kind` | {'str': 4717} |
| `memAvailableKb` | {'int': 4717} |
| `memTotalKb` | {'int': 4717} |
| `otherPssKb` | {'int': 4717} |
| `processes` | {'int': 4717} |
| `pssFallbackProcesses` | {'int': 4717} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4717} |
| `boundedLogPssKb` | {'int': 4717} |
| `boxNodeOtherPssKb` | {'int': 4717} |
| `cookiePersistPssKb` | {'int': 4717} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4717} |
| `execDaemonWindowProcesses` | {'int': 4717} |
| `execDaemonWindowPssKb` | {'int': 4717} |
| `kind` | {'str': 4717} |
| `playwrightServerPssKb` | {'int': 4717} |
| `playwrightWorkerPssKb` | {'int': 4717} |
| `sandHostPssKb` | {'int': 4717} |
| `sessionSyncPssKb` | {'int': 4717} |
| `supervisorPssKb` | {'int': 4717} |
| `uaGovernorPssKb` | {'int': 4717} |
| `unrecognizedNodeProcesses` | {'int': 4717} |
| `unrecognizedNodePssKb` | {'int': 4717} |
| `webBotAuthPssKb` | {'int': 4717} |
| `windowRouterPssKb` | {'int': 4717} |
| `xfcePanelPssKb` | {'int': 4717} |
| `xvfbPssKb` | {'int': 4717} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1062} |
| `kind` | {'str': 1062} |
| `source` | {'str': 1062} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4717 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
