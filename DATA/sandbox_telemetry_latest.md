# sandbox_telemetry_parse — 2026-12-15 17:52:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2817820 lines=6182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2748 |
| `process_role_sample` | 2748 |
| `store_fuse_start` | 676 |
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
| `chromeBrowserPssKb` | {'int': 2748} |
| `chromeGpuPssKb` | {'int': 2748} |
| `chromeOtherPssKb` | {'int': 2748} |
| `chromeProcesses` | {'int': 2748} |
| `chromeProfiles` | {'int': 2748} |
| `chromeRendererMaxPssKb` | {'int': 2748} |
| `chromeRendererPssKb` | {'int': 2748} |
| `chromeRenderers` | {'int': 2748} |
| `chromeTabs` | {'int': 2748} |
| `chromeTabsProbedProfiles` | {'int': 2748} |
| `chromeUtilityPssKb` | {'int': 2748} |
| `desktopPssKb` | {'int': 2748} |
| `hostPssKb` | {'int': 2748} |
| `kind` | {'str': 2748} |
| `memAvailableKb` | {'int': 2748} |
| `memTotalKb` | {'int': 2748} |
| `otherPssKb` | {'int': 2748} |
| `processes` | {'int': 2748} |
| `pssFallbackProcesses` | {'int': 2748} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2748} |
| `boundedLogPssKb` | {'int': 2748} |
| `boxNodeOtherPssKb` | {'int': 2748} |
| `cookiePersistPssKb` | {'int': 2748} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2748} |
| `execDaemonWindowProcesses` | {'int': 2748} |
| `execDaemonWindowPssKb` | {'int': 2748} |
| `kind` | {'str': 2748} |
| `playwrightServerPssKb` | {'int': 2748} |
| `playwrightWorkerPssKb` | {'int': 2748} |
| `sandHostPssKb` | {'int': 2748} |
| `sessionSyncPssKb` | {'int': 2748} |
| `supervisorPssKb` | {'int': 2748} |
| `uaGovernorPssKb` | {'int': 2748} |
| `unrecognizedNodeProcesses` | {'int': 2748} |
| `unrecognizedNodePssKb` | {'int': 2748} |
| `webBotAuthPssKb` | {'int': 2748} |
| `windowRouterPssKb` | {'int': 2748} |
| `xfcePanelPssKb` | {'int': 2748} |
| `xvfbPssKb` | {'int': 2748} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 676} |
| `kind` | {'str': 676} |
| `source` | {'str': 676} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2748 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
